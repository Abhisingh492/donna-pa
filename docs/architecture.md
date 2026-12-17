# Donna V1 · System architecture

[Project overview](../README.md) · [RAG pipeline](rag-pipeline.md) · [Failure handling](#failure-handling)

Donna serves a personal portfolio through a signed-in chat. Two workflows meet at one database table. A local script prepares the evidence in advance. Each chat request searches that evidence and streams an answer back to the browser. Updating the notes requires another ingestion run.

![The server checks the session and IP allowance, embeds the question, retrieves evidence and streams a Groq answer](assets/diagrams/system-architecture.svg)

The arrows show execution order. The Next.js server calls each provider directly. For example, Redis returns a rate-limit decision to the API and never calls Gemini.

## Deployment and ownership

The Vercel deployment serves the Next.js UI and route handlers. The browser keeps the current conversation in React state and sends that history with each question. Refreshing the page clears it. The knowledge table stores the portfolio material independently of the conversation.

| Boundary | Responsibility | Implementation |
| --- | --- | --- |
| Browser | Submit history, decode streamed bytes and render Markdown | [Chat page](../src/app/chat/page.tsx) |
| Next.js access control | Protect the chat page and API, validate configured credentials and manage sessions | [Proxy](../src/proxy.ts) · [NextAuth](../src/auth.ts) |
| Request handler | Verify the session again, enforce limits, validate messages, prepare the prompt and call Groq | [POST /api/chat](../src/app/api/chat/route.ts) |
| Resource control | Check the IP-based sliding window in Upstash Redis | [Rate limiter](../src/lib/ratelimit.ts) |
| Retrieval | Embed a query with Gemini and request matching sections from Supabase | [Retrieval service](../src/lib/rag.ts) |
| Diagnostics | Correlate lifecycle events and redact configured secrets | [Logger](../src/lib/logger.ts) |
| Local preparation | Read Markdown, embed sections with Gemini and replace knowledge rows | [Ingestion script](../scripts/ingest.ts) |

## Request lifecycle

The following sequence starts after the proxy admits the request. It shows a successful lookup with Redis configured.

```mermaid
sequenceDiagram
    participant UI as Browser
    participant API as Chat API
    participant Auth as NextAuth
    participant Redis as Upstash
    participant G as Gemini
    participant DB as Supabase
    participant L as Groq
    UI->>API: POST /api/chat with message history
    API->>Auth: Check session
    Auth-->>API: Session identity
    API->>Redis: Check IP allowance
    Redis-->>API: Allow request
    API->>API: Validate messages and prepare query
    API->>G: Embed retrieval query
    G-->>API: 768 values
    API->>DB: Match normalized vector with count and threshold
    DB-->>API: Ranked sections
    API->>L: System prompt with evidence plus validated history
    loop While generation continues
        L-->>API: Text delta
        API-->>UI: UTF-8 bytes
        UI->>UI: Decode and render Markdown
    end
    API-->>UI: Close stream
```

### Admission and resource limits

NextAuth checks one configured username and password pair. A successful login establishes access to the shared portfolio. It does not identify individual recruiters.

The API checks the IP allowance **before parsing the body**, so a malformed authenticated request can consume capacity. It takes the first forwarded address, falls back to the real-IP header and finally uses a shared anonymous identifier. This relies on the deployment's forwarding headers. Visitors behind one address share a window of 10 requests per 60 seconds.

The handler accepts up to 20 messages. Each must have a user or assistant role and string content of at most 4,000 characters. After ten complete exchanges, another question produces 21 messages. Clearing the chat starts a fresh history. Waiting for the rate window to reset cannot fix the message count.

### Data sent to providers

| Provider | Data used in this path |
| --- | --- |
| Upstash | IP-based limiter identifier |
| Gemini | Labeled knowledge sections during ingestion, prepared query text during chat |
| Supabase | Knowledge rows during ingestion, then a query vector, result count and threshold during retrieval |
| Groq | Assistant instructions, retrieved text and the submitted conversation |

Both database clients use a server-side service-role credential. The database export confirms row-level security on `public.knowledge_chunks`. The export set did not include policy definitions or grants. Service-role access can bypass RLS, so application authorization and keeping the key off the client are essential. See [Supabase role behavior](https://supabase.com/docs/guides/database/postgres/row-level-security#bypassing-row-level-security).

### Streaming the response

The server iterates over Groq completion chunks and extracts text deltas. A `TextEncoder` writes those deltas into a Web `ReadableStream`. The response uses `text/plain; charset=utf-8`. In the browser, a streaming `TextDecoder` handles characters split across byte boundaries. The page appends decoded text to the last assistant message and renders Markdown as it arrives.

## Failure handling

| Condition | V1 behavior |
| --- | --- |
| Missing session | The proxy can redirect to sign-in. The handler's own session check returns HTTP 401. |
| IP allowance exhausted | HTTP 429. The UI asks the visitor to wait. |
| Redis missing or check throws | Log the condition and allow the request. The limiter cannot enforce a hard spending cap. |
| Invalid JSON, message shape or size | HTTP 400. The handler stops before retrieval. |
| Empty query, no match, retrieval error or five-second deadline | Continue with empty context. The prompt tells Donna to acknowledge missing facts. |
| Unhandled error before the stream starts | The handler's outer catch returns HTTP 500. |
| Groq throws during streaming | The server logs the error and closes the stream. A partial answer can look complete in the browser. |
| Browser fetch or read throws | The page appends a generic error message. There is no automatic retry. |

The retrieval deadline covers embedding and lookup together. It does not bound generation time. Clearing the chat during streaming resets the message list while the reader can still be writing to it.

## Diagnosing a request

The API accepts an incoming `x-request-id` or generates an ID. It passes that value to rate limiting and retrieval, then uses it for generation and stream events. Authentication callbacks also log outcomes independently.

A **synthetic** retrieval event illustrates the fields to look for. The timing is illustrative.

```json
{
  "timestamp": "2026-12-17T10:30:00.000Z",
  "level": "info",
  "message": "RAG retrieval completed",
  "requestId": "example-request-id",
  "durationMs": 420,
  "chunksCount": 0,
  "contextLength": 0,
  "isEmptyContext": true
}
```

If Donna says she lacks information, inspect the retrieval events for the same ID. A timeout can produce both a timeout error and an empty completion. Check for errors before concluding that the knowledge base lacks a matching section. If the answer stops mid-sentence, check stream errors next.

Standard logs can contain IP addresses and usernames. With `advanced_logging=true`, diagnostics can include the request body, retrieval query, source names, scores and full prompt. The prompt can contain private notes. Secret redaction does not anonymize personal information. Keep real logs out of public examples.

[Explore the retrieval algorithm](rag-pipeline.md) · [Local setup](../README.md#local-setup)
