# Donna V1 · Engineering decisions and trade-offs

[Overview](../README.md) · [Evolution](#evolution-of-donna) · [Knowledge](#ai-and-knowledge) · [Retrieval](#retrieval-and-generation) · [Infrastructure](#application-and-infrastructure) · [Lessons](#lessons-learned)

I built Donna so someone considering me for a role could ask their own questions about my work and education. I also wanted a project where I could implement RAG myself, learn Redis and find out what it takes to run a personal AI assistant on free-tier services.

Those goals matter when judging the design. For example, my knowledge base was small enough to send in a prompt. Building a retrieval pipeline still made sense to me because I wanted to learn how each part worked.

## Evolution of Donna

I started from scratch and tested Donna locally before I committed a version I was happy with. The first commit captures a working application. It leaves out the earlier experiments, including my model comparisons.

| Date | What changed in Git |
| --- | --- |
| 9 Oct 2026 | [First committed build](https://github.com/Abhisingh492/donna-pa/commit/fec951d) already had a résumé in the system prompt, protected chat, Groq inference and streaming. |
| 9 Oct | [Login and chat polish](https://github.com/Abhisingh492/donna-pa/commit/c36ab3e), [IP throttling](https://github.com/Abhisingh492/donna-pa/commit/8218cd2), [in-chat errors](https://github.com/Abhisingh492/donna-pa/commit/c71d728) and [Markdown rendering](https://github.com/Abhisingh492/donna-pa/commit/810870a) followed. |
| 10 Oct | [RAG integration](https://github.com/Abhisingh492/donna-pa/commit/6165c5d) moved knowledge out of the route and introduced Markdown ingestion, Gemini embeddings and Supabase retrieval. |
| 10 Oct | [Structured logging](https://github.com/Abhisingh492/donna-pa/commit/a74d647) connected request, retrieval and streaming events. |
| 26 Nov | [Next.js maintenance](https://github.com/Abhisingh492/donna-pa/commit/81f9bb5) upgraded the framework from 16.4.0 to 16.4.6. |

```mermaid
flowchart TD
    subgraph First[First committed build]
        A[Résumé in source code] --> B[Fixed system prompt]
    end
    subgraph RAG[Later V1 build]
        C[Markdown notes] --> D[Gemini document embeddings]
        D --> E[(Supabase)]
        F[Embedded question] --> E
        E --> G[Prompt with selected passages]
    end
    B --> H[Groq GPT-OSS 120B]
    G --> H
    H --> I[Streamed answer]
```

Both versions used the same answer model. The paths above show how the evidence reaching it changed. The records below distinguish my reasons at the time from trade-offs I can see now. The alternatives are design comparisons unless I describe testing them.

## AI and knowledge

### ED-01 · Move from a fixed prompt to retrieval

I wanted Donna to know more than my résumé, starting with my academic background. I could have appended those facts to the original prompt. Instead, I used this expansion to learn how to prepare documents, find relevant passages and supply evidence at question time.

I can now refresh knowledge without editing the chat route. The price is a new failure mode. A fact can be in my notes and still be absent from an answer. I would compare against the original full-context approach on the same questions before claiming a quality or cost improvement.

[Ingestion](../scripts/ingest.ts) · [Query path](../src/lib/rag.ts)

### ED-02 · Choose inference and embedding providers separately

I tried Llama 3.3 70B, Mixtral 8x7B and GPT-OSS 120B. With default prompting, GPT-OSS 120B sounded more natural to me and seemed more accurate on my questions. That was a manual comparison for Donna. I did not collect benchmark scores. Groq's free tier fit my needs.

I had used OpenAI text embeddings in earlier projects. For Donna I wanted a free-tier option and chose Gemini. I can change the [answer model](../src/app/api/chat/route.ts) independently. Changing the [embedding model](../src/lib/rag.ts) would require checking compatibility and rebuilding the document vectors for a different embedding space. If provider quotas become restrictive, I would evaluate these two workloads separately.

### ED-03 · Maintain knowledge as Markdown

I found it easier to organize résumé and academic details in Markdown. I can edit a heading or paragraph in a text editor. The [script](../scripts/ingest.ts) reads local files, so edits stay local until I rerun ingestion. Frequent updates or more authors would make a managed editing workflow worth considering.

### ED-04 · Keep related facts in one section

I wanted a project description and its supporting details to stay together. The [chunker](../scripts/ingest.ts) uses second-level headings as boundaries. Fixed-size splitting would give me more predictable lengths but could separate a decision from its explanation.

The [V1 snapshot](rag-pipeline.md#corpus-snapshot) ranged from 82 to 2,242 characters per chunk. If broad sections start returning unrelated details, I would first split those headings and check the same questions again.

### ED-05 · Use 768 dimensions and L2 normalization

Claude recommended a configuration I had used in earlier projects. I kept the same dimensions and normalization for [documents](../scripts/ingest.ts) and [queries](../src/lib/rag.ts). Validation catches malformed vectors before lookup. The database also expects 768 values.

I haven't compared dimensions on Donna's questions. I would run that evaluation before changing the column dimension and rebuilding the corpus. The [normalization example](rag-pipeline.md#embedding-and-normalization) explains what happens to each vector.

### ED-06 · Store text and vectors in Supabase

Free-tier availability mattered, as did being able to see and control my data. With PostgreSQL and pgvector, I can inspect the passage, its metadata and the [SQL ranking function](rag-pipeline.md#ranking-and-filtering) in the same system.

An in-memory search would have been feasible for ten chunks. Supabase gave me persistent, inspectable storage, but setting up the database was one of the hardest parts of V1. Reproducing the schema in a fresh environment is the next practical test of that setup.

### ED-07 · Configure HNSW for cosine search

I added the [HNSW index](rag-pipeline.md#index-and-search-metric) on Claude's recommendation. Its operator class matches cosine distance. Approximate search brings index maintenance costs and can miss neighbors that exact search would find.

With ten chunks, a sequential scan may be cheaper. I haven't verified the query plan. As the corpus grows, I would inspect the plan and compare latency and returned neighbors against an exact scan before tuning the index.

## Retrieval and generation

### ED-08 · Start with explicit retrieval limits

These were initial settings. I haven't optimized them against a labeled question set.

| [Retrieval setting](../src/lib/rag.ts) | Starting value | What I would check before changing it |
| --- | --- | --- |
| Maximum matches | 4 from the app | Do omitted sections contain evidence the answer needs? |
| Cosine similarity | Strictly above 0.5 in SQL | How often does the cutoff discard useful evidence or admit irrelevant text? |
| Query length | 1,000 characters | Does truncation remove a qualifier that changes the question? |
| Retrieval deadline | 5 seconds | How often does a useful lookup time out? |

The [SQL function](rag-pipeline.md#ranking-and-filtering) defaults to five matches when a caller omits the count. Donna passes its own value. Increasing that count can bring more evidence into the prompt and increase input token use.

### ED-09 · Expand short follow-ups without a second generation call

In earlier projects I saw poor follow-up quality when a question lost its subject. I reused the same six-word threshold here. The [chat handler](../src/app/api/chat/route.ts) appends the previous user question when the latest one has fewer than six whitespace-separated tokens.

This avoids a separate model call for rewriting, but the heuristic is sensitive to punctuation. In the [recorded example](rag-pipeline.md#worked-example), a space before the question mark pushes the count to six. Expansion is skipped. Donna still answers on topic, and the answer model still has the conversation history. The recording alone cannot tell me which evidence produced the answer.

I would test repeated follow-ups and abrupt topic changes before deciding whether a dedicated query rewrite earns its extra latency.

### ED-10 · Define the assistant's scope upfront

I wanted preventive safeguards from the beginning. The original assistant was meant to answer questions about me or herself and decline unrelated topics. With retrieval, the [prompt](../src/app/api/chat/route.ts) also tells Donna to treat passages as data, rely on supplied facts and acknowledge gaps.

The [salary exchange](assets/screenshots/grounding.png) shows one successful fallback. A prompt cannot guarantee grounding. I would check unsupported questions alongside questions with known answers to catch both invented claims and unnecessary refusals.

### ED-11 · Continue with empty context on retrieval failure

This was an initial implementation default. The [retrieval service](../src/lib/rag.ts) returns empty context after an error or timeout. Greetings can still work, but a factual question during an outage can sound like a gap in my knowledge. The generation call still consumes resources.

If these failures become frequent, I would distinguish an unavailable lookup from a successful search with no matches and offer a retry for the former.

## Application and infrastructure

### ED-12 · Keep the frontend and backend together

I had worked with Next.js and TypeScript before and wanted the [chat page](../src/app/chat/page.tsx) and [API](../src/app/api/chat/route.ts) in one repository. I could follow a question from the submit handler to the model call in one place. The UI and API share a deployment lifecycle. An independent client or backend scaling requirement would give me a reason to revisit that boundary.

### ED-13 · Stream answers from the first build

I had used streaming in previous projects. Visitors can start reading as text arrives. The [stream lifecycle](architecture.md#streaming-the-response) also creates a distinction between starting a successful response and finishing it. A midstream error can leave a partial answer on screen. I would address completion detection and cancellation together when improving retries.

### ED-14 · Protect access with NextAuth

My main concern was protecting free-tier resources. I also wanted to try NextAuth. One [configured credential pair](../src/auth.ts) kept access simple, but a recruiter arriving independently cannot start a chat or receive a personal allowance. The [recorded demo](../README.md#donna-in-action) lets visitors explore Donna without shared credentials. Individual access would require a different identity model.

### ED-15 · Limit requests by IP with Redis

I routinely use IP throttling in my projects. Learning Redis was already on my list, and Upstash gave me a way to use it here. I considered ten requests per minute enough for a conversation. That judgment wasn't based on a load test.

The [sliding window](../src/lib/ratelimit.ts) shares a counter across requests, including visitors on the same network. If Redis is missing or throws, requests continue. I would revisit the identifier if legitimate visitors block each other, and the failure policy if strict spending limits become necessary.

### ED-16 · Make debugging part of the application

Logs are the first place I look for hidden bugs. I routinely instrument execution paths and put detailed diagnostics behind a flag. In Donna, [request IDs](architecture.md#diagnosing-a-request) help me distinguish an empty search from a provider failure before I start changing prompts.

The [logger](../src/lib/logger.ts) keeps lifecycle events active. I intend to keep verbose diagnostics off during normal production use. Enabling them can expose conversations and retrieved notes, even with credential redaction. I would reassess logged fields whenever the knowledge base gains more personal material.

### ED-17 · Operate across five free tiers

I used the free tiers of Vercel for hosting, Groq for inference, Gemini for embeddings, Supabase for storage and Upstash for throttling. Vercel's free hosting was my reason for choosing it. This describes my V1 setup. Future usage and provider terms can change the cost.

Managing several providers was a bigger challenge than choosing any one of them. A single question can depend on four external services beyond hosting. Precomputing document vectors saves repeated embedding work, but every full refresh embeds unchanged sections again. For a larger collection, I would measure how much work comes from unchanged files before introducing incremental ingestion.

## Technical debt

| Symptom | First thing I would inspect |
| --- | --- |
| An answer omits a known fact | Compare expected sections with retrieved ones before adjusting model instructions. |
| Prompts keep growing | Inspect repeated source labels and the full history submitted on each turn. |
| A long chat stops accepting questions | Check the 20-message cap separately from the IP window. |
| Knowledge disappears after a refresh | Check whether insertion failed after the [full-table delete](rag-pipeline.md#replacing-stored-knowledge). |
| An answer stops halfway | Compare the [stream events](architecture.md#failure-handling) with any client-side clear or read error. |

## Lessons learned

Before Donna, I knew little about what Upstash, Supabase and Vercel offered. Getting them to work together taught me where to look when a question reaches the API but the answer lacks the evidence I expected.

I used Codex, GitHub Copilot, Jules, Grok and Claude in the browser, mostly on free tiers. I approached each implementation as something to learn. The HNSW index is a good example. I can explain why it matches the query and still have an open question about whether PostgreSQL uses it for this dataset.

**Would I start differently?** No. I wanted the experience of building Donna from scratch. Testing locally, starting with a résumé in the prompt and then moving to retrieval gave me a working baseline I could compare with each new piece. I have plenty I want to improve, and I would keep that learning sequence.

[System architecture](architecture.md) · [RAG pipeline](rag-pipeline.md) · [Back to Donna](../README.md)
