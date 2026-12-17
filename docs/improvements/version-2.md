# Donna V2 improvements

Donna V1 is live on Vercel with signed-in chat. V2 focuses on making Donna easier for recruiters to discover, try, and return to while staying within the project's free-tier limits.

Each improvement will get a decision document under `docs/Implementation_decisions/` before feature work begins.

## 1. Public portfolio page and demo video

**Implementation order:** Last, after the other V2 improvements are integrated and tested on `dev`. See the [approved approach](../Implementation_decisions/public-portfolio-and-demo-video.md).

Add a public introduction to Donna with a short, captioned, click-to-play demo and links to Abhishek's work. Show a real recruiter question and a follow-up. Include a few starter questions oriented around the work a recruiter is hiring for.

## 2. Email OTP sign-in and usage limits

See the [approved approach](../Implementation_decisions/email-otp-and-usage-limits.md).

Let visitors enter their email, receive a one-time code in their own inbox, and sign in to chat after entering it. Keep NextAuth.js for sessions. Protect the free tiers with limits on code requests and verification attempts, a per-account chat allowance, and an app-wide daily chat cap.

## 3. Recruiter activity tracking

See the [approved approach](../Implementation_decisions/recruiter-activity-tracking.md).

Record successful sign-ins and their timestamps, questions submitted, and completed answers against a verified account. Use those events to measure engagement. Keep conversation content separate from activity records.

## 4. Portfolio knowledge and source citations

See the [approved approach](../Implementation_decisions/portfolio-knowledge-and-citations.md).

Cover what Abhishek personally built, the decisions he made, and the outcomes. Link factual answers to supporting portfolio material. Evaluate answers to known questions, follow-ups, and questions the sources cannot answer.

## 5. Chat reliability

Keep longer conversations usable as the chat history grows. Make clearing the chat safe while an answer is streaming. Show when a response was interrupted and let the visitor retry.

## 6. GitHub presentation and reproducible setup

Replace the starter README with Donna's purpose, architecture, demo, and local setup. Include sample knowledge data and the database schema and retrieval function needed to reproduce the retrieval pipeline.

## 7. Speech-to-text and text-to-speech redesign

Let visitors dictate an editable draft before sending and choose when to read an answer aloud. Keep text chat available on browsers without speech support.

## 8. GitHub repository Q&A

Repository questions in V2 use approved documents in Supabase. See the [portfolio knowledge and citations decision](../Implementation_decisions/portfolio-knowledge-and-citations.md). Live GitHub retrieval is deferred.

## 9. Contact Abhishek through Donna

Help a signed-in visitor draft an email, edit it, and explicitly confirm before Donna sends it to Abhishek. Discuss a starting limit of one successful send per verified account in a rolling 24-hour window.

## 10. Saved conversations and resume

Restore a visitor's private chat history when they sign back in with the same verified email, including on another device. Carry relevant context into the next reply. Opening a saved chat uses zero model calls and zero messages from the allowance. Preserve the remaining allowance for the current quota window across sign-ins.
