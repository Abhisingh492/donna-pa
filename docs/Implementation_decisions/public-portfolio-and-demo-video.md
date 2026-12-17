# Public portfolio page and demo video

Improvement 1 in the [Donna V2 brief](../improvements/version-2.md). This is the final V2 feature to implement. Build the public page and record the demo after the other planned improvements have been integrated and tested locally on `dev`.

## Goal

Give a signed-out recruiter a quick way to understand what Abhishek built, see Donna handle a real question, and inspect the source on GitHub.

## Page

- Serve the public page at `/`. Introduce Abhishek Singh and explain what visitors can ask Donna about.
- Put a click-to-play demo near the introduction. Use an unlisted YouTube embed with captions and a direct watch link.
- Link to the Donna repository and include any public résumé or portfolio links Abhishek approves. Show two sample recruiter questions.
- Link **Try Donna** to the email OTP sign-in flow. Enforce authentication for the live chat page and API.

## Demo

Record a 60–90 second walkthrough of the tested V2 build with Donna itself as the featured project. Start with a recruiter question such as “What did Abhishek personally build in Donna?” Ask one follow-up about an engineering decision, then show where to inspect the project on GitHub. Use questions whose answers have been verified against portfolio evidence. Record with a demo session and public portfolio material.

## Acceptance criteria

- A signed-out visitor can open `/` directly, understand what Donna does, and reach the GitHub repository.
- On desktop and mobile, the visitor can start the video, enable captions, and use the direct watch link. The play control and links work with the keyboard.
- Loading the page and watching the video trigger zero model API calls.
- **Try Donna** starts the email OTP flow, and chat access requires a valid session.

## Release sequence

Create the feature branch from `dev` after the other V2 improvements have passed local integration testing. Build and test the page against that version, then merge the feature back into `dev`. Verify the complete recruiter flow locally on `dev` before promoting V2 to `main` for the Vercel production deploy.
