![Donna — AI personal assistant](docs/assets/branding/readme-banner.png)

# Get to know me. Just ask Donna.

I'm [Abhishek Singh](#contact). Donna is my AI personal assistant and interactive portfolio. Ask her about my education, the projects I've built, or the technical decisions behind them. She searches my personal knowledge base and streams an answer back as you chat.

[Donna in action](#donna-in-action) · [Architecture](docs/architecture.md) · [RAG pipeline](docs/rag-pipeline.md) · [Engineering decisions](docs/engineering-decisions.md) · [Local setup](#local-setup) · [Contact](#contact)

## Donna in action

[Watch the 67-second product walkthrough](https://github.com/Abhisingh492/donna-pa/releases/tag/v1.0.0#walkthrough) · No Donna login required

![Donna answers a follow-up about the problem a voice AI pitch coach solves](docs/assets/demo/donna-preview.gif)

After asking about the project's technology stack, I ask what problem it solves. Donna describes how the pitch coach gives people feedback as they practise. The [worked example](docs/rag-pipeline.md#worked-example) shows why the conversation history matters even when the search uses only the latest question.

**Screenshots** · [Welcome](docs/assets/screenshots/welcome.png) · [Technical skills](docs/assets/screenshots/technical-skills.png) · [Project stack](docs/assets/screenshots/technologies.png) · [Follow-up](docs/assets/screenshots/follow-up.png) · [When information is missing](docs/assets/screenshots/grounding.png)

## Example questions

> What did Abhishek study?
>
> Which of his projects uses semantic search?
>
> How did he implement it?

That last question makes sense in conversation, but “it” gives a search engine very little to work with. For short follow-ups like this one, Donna includes the preceding question in the search. The answer model also receives the conversation history.

**Access:** The deployed chat requires a username and password. [Email me](mailto:singh.abhishek151193@gmail.com) for a walkthrough.

## Why I built Donna

I wanted to stand out as a job applicant by giving people a way to explore my background on their own terms. A recruiter can ask about my experience, while an engineer can follow a project from the original problem down to an implementation choice.

I also wanted to see how far I could take an AI product on free-tier infrastructure. That shaped how I split work between preparing the knowledge base and answering each question.

**Why Donna?** I named her after Donna Paulsen from *Suits*. The way she anticipates what Harvey Specter needs is my idea of an exceptional personal assistant.

## Architecture

Donna uses retrieval-augmented generation (RAG). I write Markdown notes about my background. At question time, Donna looks up relevant sections and supplies them to the language model as evidence for its answer.

[System architecture](docs/architecture.md) covers the request lifecycle, streaming and failure handling. The [RAG guide](docs/rag-pipeline.md) follows a question from query preparation through the actual SQL retrieval function.

![Donna V1 request path from browser through the chat API, IP checks, embedding, search and generation](docs/assets/diagrams/system-architecture.svg)

### Knowledge storage and search

Supabase hosts **PostgreSQL with pgvector 0.8.2**. Each section has a 768-dimensional embedding. The database ranks passages by cosine distance and has an **HNSW index** configured with `vector_cosine_ops`. The V1 snapshot contained 10 chunks from 4 sources. Index use and speedup haven't been measured.

| Stage | How it works |
| --- | --- |
| [Prepare knowledge](scripts/ingest.ts) | The ingestion script splits Markdown at second-level headings, batches sections for Gemini, validates each vector and normalizes it to unit length before storage. |
| [Find evidence](src/lib/rag.ts) | Donna embeds the query and calls `match_knowledge_chunks`. By default, the app requests up to four sections with cosine similarity **above 0.5**. |
| [Generate an answer](src/app/api/chat/route.ts) | The prompt tells the model to use retrieved evidence for facts about me and acknowledge gaps. Groq streams the response from `openai/gpt-oss-120b`. |
| [Display the conversation](src/app/chat/page.tsx) | React updates the answer as text arrives and renders GitHub-flavored Markdown. |

<details>
<summary>Model and retrieval settings</summary>

| Setting | Default |
| --- | --- |
| Embedding model | `gemini-embedding-001` |
| Vector dimensions | 768 |
| Retrieval count | `RAG_TOP_K=4` |
| Minimum similarity | `RAG_MIN_SIMILARITY=0.5` |
| Retrieval query length | 1,000 characters |
| Retrieval timeout | 5 seconds |

</details>

## Engineering decisions

The first version I committed sent my résumé with every question. Adding my academic background gave me a reason to build a retrieval pipeline myself. [Read the 17 V1 decision records](docs/engineering-decisions.md) for the model comparisons, design trade-offs and lessons from running Donna on five free-tier services.

### Working within free-tier limits

- **Compute document embeddings during ingestion.** Each search needs a query embedding. The stored document vectors can be reused until I update the knowledge base.
- **Use a simple follow-up rule.** For questions under six words, Donna adds context from the previous user question when available. This saves a separate model call, though a short change of subject can bring in irrelevant context.
- **Limit requests by IP.** [Upstash Redis](src/lib/ratelimit.ts) tracks a sliding window of 10 chat requests per minute per IP. People sharing a network can share that allowance. If Redis is unconfigured or the check fails, requests proceed, so the limiter cannot guarantee a spending cap.

### Reliability and privacy

A slow retrieval shouldn't leave someone waiting indefinitely. After five seconds, the retrieval layer falls back to empty context. The model then receives instructions to acknowledge missing information. A retrieval outage can therefore look like a gap in my knowledge base.

[NextAuth](src/auth.ts) manages sessions. [Route protection](src/proxy.ts) covers the chat page and API, and the API checks the session again. The [structured logger](src/lib/logger.ts) correlates chat, retrieval and streaming events by request ID. Standard logs include client IP and identity information. Advanced diagnostics can include conversations and retrieved notes, so I recommend leaving `advanced_logging` off when handling personal data.

## Local setup

The web app uses Next.js, React, TypeScript and Tailwind CSS. You can inspect how Donna prepares knowledge locally without an AI provider account.

Use Node.js 22 LTS and npm.

```bash
git clone https://github.com/Abhisingh492/donna-pa.git
cd donna-pa
npm ci
```

Create `knowledge/example.md` with a second-level heading and a short paragraph of sample data.

```markdown
## Projects
I built a reading tracker that groups books by topic.
```

Preview the sections without calling Gemini or writing to Supabase.

```bash
node --import tsx scripts/ingest.ts --dry-run
```

<details>
<summary>Running the full chat application</summary>

The [database reference](docs/rag-pipeline.md#vector-storage) documents the table, indexes and retrieval function. The repository excludes my private notes and has no complete database setup migration. For grounded answers, supply your own notes and a compatible Supabase database with a `knowledge_chunks` table and `match_knowledge_chunks` function.

Configure these values in a local `.env.local` file. Keep credentials out of Git.

| Service | Variables |
| --- | --- |
| NextAuth | `AUTH_SECRET`, `AUTH_USERNAME`, `AUTH_PASSWORD` |
| Inference and embeddings | `GROQ_API_KEY`, `GEMINI_API_KEY` |
| Supabase | `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` |
| Optional IP throttling | `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` |

**Before ingestion:** Use a dedicated development database. A full ingestion deletes existing knowledge rows before inserting replacements. A failed insert can leave the table incomplete.

Once your services are configured, run `npm run dev` and open [localhost:3000](http://localhost:3000).

</details>

## V1 limitations

- Conversation history lives in the current page and disappears on refresh. The API accepts up to 20 messages per request, so longer conversations require clearing the chat.
- Answers depend on coverage and retrieval quality. V1 doesn't display source citations.
- Sign-in uses one configured credential pair. There is no public registration.

## Contact

**Abhishek Singh** · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-76b07a15b) · [GitHub](https://github.com/Abhisingh492) · [singh.abhishek151193@gmail.com](mailto:singh.abhishek151193@gmail.com)
