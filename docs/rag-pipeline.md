# Donna V1 · Retrieval-augmented generation

[Project overview](../README.md) · [Architecture](architecture.md) · [Database](#vector-storage) · [Worked example](#worked-example)

A visitor asks “What problem was he solving?” The question alone names no project. Donna has two sources of context: a short search query built from user turns and the longer conversation supplied to the answer model. Understanding that difference explains both the strengths and the limits of this implementation.

## Why retrieval?

My education and project history live in Markdown files I can update independently of the model. Sending every note with every question would consume more prompt space as the collection grows. Fine-tuning could adapt behavior, but a factual update would still need a way to reach the model. With retrieval, I can refresh the stored evidence and select a few relevant sections for each answer. The trade-off is that an accurate note can be missed during search.

## Preparing the knowledge base

![Offline ingestion from Markdown sections through Gemini embedding and normalization to replacement of Supabase rows](assets/diagrams/knowledge-ingestion.svg)

The [ingestion script](../scripts/ingest.ts) reads sorted Markdown filenames in the local `knowledge/` directory. A line beginning with `## ` starts a section. The parser warns about text before the first section and skips empty bodies. It warns when a chunk exceeds 800 words but keeps the section intact.

For example, this fictional `example.md` produces two chunks.

```markdown
## Project
I built a reading tracker that groups books by topic.

## Design
I stored topic labels separately so readers could rename them.
```

The first chunk has `source = example.md` and `section = Project`. Its metadata includes a zero-based `chunk_index` within the file and a `word_count` for the labeled text. Gemini receives this content, including the filename stem and heading:

```text
Source: example
Section: Project

I built a reading tracker that groups books by topic.
```

Heading boundaries keep related sentences together. They also leave chunk length under the author's control. A broad section can combine unrelated facts, while a short section might contain too little context to match a paraphrase.

### Embedding and normalization

Both paths use `gemini-embedding-001` with 768 output dimensions. Ingestion requests `RETRIEVAL_DOCUMENT` embeddings for batches of up to five chunks. Search uses `RETRIEVAL_QUERY` for one prepared question. Transient ingestion errors allow up to five attempts per embedding batch, with waits of 1, 2, 4 and 8 seconds.

The application checks dimensions, rejects non-finite values and requires a finite, nonzero magnitude. It divides every component by the vector's L2 norm. For a small illustrative vector:

$$
v=(3,4,0),\qquad \lVert v\rVert_2=\sqrt{3^2+4^2+0^2}=5,\qquad \hat v=(0.6,0.8,0)
$$

The same operation gives each valid 768-dimensional vector unit length while preserving direction. Cosine similarity already accounts for magnitude. The SQL still uses cosine distance explicitly.

### Replacing stored knowledge

All embeddings are prepared before the script deletes rows. It refuses an empty replacement, deletes rows with non-null IDs and inserts batches of up to 50. Since the primary key cannot be null, the delete covers the whole table. The script requests and reports an exact row count afterward.

**The delete and inserts are separate operations.** A failed insertion can leave the table empty or partially populated. Use the [dry run](../README.md#local-setup) to inspect chunks without sending them to providers or replacing data.

## Vector storage

The V1 database export shows PostgreSQL on Supabase with **pgvector 0.8.2** installed in the `extensions` schema. The following describes the observed database. A complete provisioning migration is outside this guide.

| Column in `public.knowledge_chunks` | PostgreSQL type | Role |
| --- | --- | --- |
| `id` | `bigint` | Non-null primary key with a unique B-tree index. The export does not establish how IDs are generated. |
| `created_at` | `timestamp with time zone` | Non-null, defaults to `now()` |
| `content` | `text` | Labeled passage sent for embedding |
| `source` | `text` | Markdown filename |
| `section` | `text` | Heading text |
| `metadata` | `json` | Word count and chunk index |
| `embedding` | `vector(768)` | Document vector |

The last five columns allow nulls. The [retrieval service](../src/lib/rag.ts) discards returned records unless the source, section and content are strings and the score is a finite number. It does not request replacements for discarded rows.

### Corpus snapshot

The supplied V1 aggregate export counted **10 chunks from 4 sources with 10 distinct section names**. Stored content ranged from 82 to 2,242 characters, averaging 761.60. These are character lengths of stored text, including labels. They do not measure token usage. At the default count, a question can retrieve up to four of those ten chunks. A later ingestion can change all these figures.

### Index and search metric

```sql
CREATE INDEX knowledge_chunks_embedding_idx
ON public.knowledge_chunks USING hnsw (embedding vector_cosine_ops);
```

HNSW (Hierarchical Navigable Small World) supports approximate nearest-neighbor search by navigating a graph of vectors. Its cosine operator class matches the query's distance ordering. Approximate search can trade recall for speed. PostgreSQL may instead scan a small table directly. No execution plan or timing comparison was supplied, so index use and speedup remain unmeasured. See [pgvector's HNSW documentation](https://github.com/pgvector/pgvector#hnsw).

## Answering a question

![A short question is expanded, embedded and matched against stored vectors before evidence and history reach Groq](assets/diagrams/retrieval-pipeline.svg)

### Preparing the query

The [chat handler](../src/app/api/chat/route.ts) finds the latest user message and counts whitespace-separated words. The rule runs without an extra LLM call.

```mermaid
flowchart TD
    A[Latest user message] --> B{Under six words?}
    B -->|Yes| C{Previous user question available?}
    B -->|No| D[Use latest question alone]
    C -->|No| D
    C -->|Yes| E[Append previous user question]
    E --> F[Trim and keep the first 1000 characters]
    D --> F
```

The previous question contributes at most `max(0, 950 - latest.length)` characters from its beginning. The handler inserts the label `Previous user message:` between the two turns. The retrieval service then trims and caps the combined query. A short switch of topic can pull unrelated context into the search.

### Ranking and filtering

The following SQL is the exported function definition.

```sql
CREATE OR REPLACE FUNCTION public.match_knowledge_chunks(query_embedding vector, match_count integer DEFAULT 5, min_similarity double precision DEFAULT 0.5)
 RETURNS TABLE(id bigint, content text, source text, section text, similarity double precision)
 LANGUAGE sql
 STABLE
AS $function$
  select
    kc.id,
    kc.content,
    kc.source,
    kc.section,
    1 - (kc.embedding <=> query_embedding) as similarity
  from knowledge_chunks kc
  where 1 - (kc.embedding <=> query_embedding) > min_similarity
  order by kc.embedding <=> query_embedding
  limit match_count;
$function$
```

The [pgvector cosine distance operator](https://github.com/pgvector/pgvector#querying) is `<=>`. For nonzero vectors, subtracting the distance from one gives cosine similarity:

$$
s(q,d)=\frac{q\cdot d}{\lVert q\rVert_2\lVert d\rVert_2}
$$

The function ranks by ascending distance, so closer matches appear first. A score measures alignment in embedding space. It gives no probability that a generated claim is true.

| Setting | Effective behavior |
| --- | --- |
| Count | The application supplies `RAG_TOP_K`, default **4**. The SQL default **5** applies only if the caller omits that argument. |
| Threshold | The application supplies `RAG_MIN_SIMILARITY`, default **0.5**. SQL requires a score strictly above it. The subsequent application check uses `>=` and cannot restore excluded rows. |

For illustrative scores of 0.82, 0.63, 0.50 and 0.41, only the first two qualify at the default threshold. Donna can receive fewer than four sections.

### Evidence and generation

The service prefixes each passage with its source and section and joins passages with a line containing `---`. Because ingestion already embeds those labels in the stored text, a passage can repeat them. Scores are kept in retrieval diagnostics and omitted from the evidence block.

The system prompt identifies Donna, limits the topic, and instructs the model to treat retrieved material as data, use it for facts about Abhishek and acknowledge gaps. The API sends the system prompt followed by validated conversation history to Groq's `openai/gpt-oss-120b`. These instructions guide generation but cannot guarantee factual accuracy. V1 does not render source citations.

```mermaid
flowchart TD
    A{Nonempty query?} -->|No| E[Empty context]
    A -->|Yes| B[Embed and search within five seconds]
    B -->|Error or deadline| E
    B -->|Success| C{Valid matches?}
    C -->|No| E
    C -->|Yes| D[Include ranked passages]
    D --> F[Generate with history]
    E --> F
```

The timeout aborts the request through a shared signal. An empty context can reflect a genuine knowledge gap or a service failure. [Request logs](architecture.md#diagnosing-a-request) help distinguish those cases.

## Worked example

In the recorded demo, a question about an AI project is followed by a [technology question](assets/screenshots/technologies.png) and then a question about the problem. A single space affects retrieval. The recorded input has a space before the question mark, so splitting on whitespace yields **six tokens**, including the punctuation. V1 expands only inputs with fewer than six. The reconstructed search text is therefore just:

```text
what problem was he solving ?
```

If the visitor instead typed the same question without that space, the count would fall to five. The reconstructed query would include the previous turn, shown here with its original spelling:

```text
what problem was he solving?

Previous user message: what technologu did he used ?
```

In both cases, the original project question falls outside the search query. Groq still receives the earlier conversation, including Donna's description of a voice AI pitch coach.

![Donna explains the pitch-coaching use case in the recorded follow-up](assets/screenshots/follow-up.png)

The answer stays on topic. Without a matching retrieval trace, the screenshot cannot tell us which sections were found or how much the answer relied on history. The [salary question](assets/screenshots/grounding.png) shows Donna acknowledging missing information in one exchange.

## Evaluating retrieval quality

To separate search quality from generation quality, pair each test question with expected source sections and check the returned sections before reviewing the answer.

| Test | What to inspect |
| --- | --- |
| Direct academic question and a paraphrase | Does each query retrieve the expected section? |
| Short follow-up and a second follow-up | Compare returned sections with the project named in the first turn. |
| Abrupt topic change | Check whether the previous question overwhelms the new intent. |
| Unsupported or unrelated question | Check for unsupported claims and distinguish missing evidence from a failed lookup. |

The recording supplies qualitative examples. No labeled benchmark, recall score, answer accuracy or retrieval latency is reported.

[Back to architecture](architecture.md) · [Return to Donna](../README.md)
