# Recruiter activity tracking

Improvement 3 in the [Donna V2 brief](../improvements/version-2.md). Use the verified account ID from [email OTP sign-in](email-otp-and-usage-limits.md) to see who signed in and how they used Donna.

## Events

| Event | When to record it |
| --- | --- |
| Successful sign-in | Once per completed OTP sign-in, using the NextAuth sign-in event. A page refresh or existing session check adds zero sign-ins. |
| Question submitted | Once per accepted question, when the server starts model work and charges the account allowance. |
| Answer completed | Once per accepted question when the server finishes streaming a nonempty answer successfully. An interrupted stream leaves the question recorded as submitted. |

Use the account ID from the session, record timestamps on the server, and assign each sign-in and chat turn a server-generated event or turn ID. Store the event type and ID so a repeated write can be deduplicated. Use the same turn ID for the question and its completed answer. [Auth.js events](https://authjs.dev/reference/core#events)

## Reporting and access

Store the events in a private Supabase table. Each event contains its type, timestamp, verified account ID, and deduplication ID. Join to the verified account when displaying the email address, and keep conversation content in the recruiter's saved chat history.

Use a saved query in the Supabase dashboard SQL Editor as the first report. Show one row per verified account with its email, most recent successful sign-in, and counts of sign-ins, submitted questions, and completed answers for the selected period. Include accounts that signed in and submitted zero questions.

Restrict event writes to Donna's backend and report access to the project owner through the Supabase dashboard. Keep activity writes outside of quota enforcement. If an activity write fails, log the failure through the existing server logger and allow the sign-in or chat to continue. [Supabase SQL Editor](https://supabase.com/docs/guides/database/overview) · [Supabase data security](https://supabase.com/docs/guides/database/secure-data)

## Acceptance criteria

- A verified sign-in appears once in the report even if the visitor refreshes the page. Two verified accounts appear on separate rows.
- One successful chat turn adds one submitted question and one completed answer. An interrupted turn adds only the submitted question. Rejected requests add zero questions.
- Retrying an activity write with the same ID leaves the counts unchanged.
- The report is accessible in the Supabase dashboard and activity rows are inaccessible to signed-out visitors and recruiter sessions through Donna.
