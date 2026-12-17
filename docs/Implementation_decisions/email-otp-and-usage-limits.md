# Email OTP sign-in and usage limits

Improvement 2 in the [Donna V2 brief](../improvements/version-2.md). Give recruiters self-service chat access while reserving 20% of Groq's free-tier capacity.

## Sign-in

1. The recruiter enters their email address on Donna's login page. Donna emails a six-digit code to that address.
2. The recruiter enters the code on the same page. Donna's existing NextAuth.js Credentials provider verifies and consumes the code on the server, then NextAuth creates the session. [Auth.js Credentials](https://authjs.dev/getting-started/authentication/credentials)
3. Use Supabase to look up or create a stable user ID for the verified email. Use that ID for chat access and account quotas. Returning visitors keep the same ID and remaining allowance across sessions and devices.

Use Upstash Redis for expiring code challenges and usage counters. Store a secret-backed digest of each code. Verification must consume the code atomically so concurrent submissions can produce only one successful sign-in. Keep codes and sender credentials out of application logs. [OWASP OTP handling](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet#one-time-password-otp-handling-and-storage)

| Control | Starting limit |
| --- | --- |
| Code | Six digits, valid for 10 minutes, single-use, with up to five verification attempts per code |
| Resend | 60-second cooldown per address plus configurable request limits per email address and IP |
| Email delivery | 50 OTP sends across Donna per rolling 24 hours |
| Chat per account | 20 questions per verified user ID per rolling 24 hours |

## Email delivery POC

Use a dedicated free Gmail account as the proposed sender. Start the implementation branch from `dev` and run the delivery POC locally before building the sign-in flow. Send test codes to Gmail and Outlook inboxes Abhishek controls. Proceed with Gmail after both messages arrive in time to complete sign-in. Use a Gmail app password if available for the chosen account and store it in server-side configuration. [Google app passwords](https://support.google.com/accounts/answer/185833) · [Gmail SMTP settings](https://support.google.com/mail/answer/7104828)

## Shared Groq budget

Donna currently uses `openai/gpt-oss-120b`. Start at 80% of Groq's published free-tier limits. Verify the Groq organization's actual limits before enabling recruiter access and reduce the app ceilings if the organization's limits are lower. [Groq rate limits](https://console.groq.com/docs/rate-limits)

| Limit | Groq Free published limit | Donna starting ceiling |
| --- | ---: | ---: |
| Requests per minute | 10 | 8 |
| Requests per 24 hours | 100 | 80 |
| Tokens per minute | 8,000 | 6,400 |
| Tokens per 24 hours | 200,000 | 160,000 |

- Reserve allowance before starting model work. Charge one account question once Gemini retrieval or Groq generation starts. Signing in, opening a saved chat, and requests rejected before model work use zero chat messages.
- Enforce the shared request and token ceilings across concurrent requests. Count every Groq attempt, including retries, in the shared request budget. Budget for the prompt, retrieved material, relevant conversation history, and completion. Keep input and completion sizes bounded. [Groq SDK retries](https://github.com/groq/groq-typescript#retries)
- Show the remaining account allowance and when more messages become available. Report a shared limit when it blocks a reply. Pause code sends and new replies if Redis cannot enforce the applicable limits.

## Acceptance criteria

- A new visitor can receive a code at their own email address and enter it on the same page to reach chat. Chat endpoints require a verified session.
- Verification rejects an expired or used code, and enforces the attempt limit. Code sends respect the cooldown and send limits.
- Signing back in with the same email preserves the user ID and available quota. Signing in and retrieving saved history use zero chat messages.
- In local tests with small configured limits, simultaneous chat requests stay within account and shared budgets. Exceeding a limit or losing Redis access prevents a new provider call subject to that limit.
