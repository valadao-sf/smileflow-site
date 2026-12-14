# SmileFlow Site — real leads

Inherits core-agents. Local facts only.

Owns: smileflow.com.br and its acquisition interactions. Product behavior lives in smileflow.
Win: a real lead submitted.

Loop: approved offer + the visitor's next action → reuse current pages and components → publish
to the live site → submit the real form or CTA at the exact URL → fix forward. Static copy edits
need no full app build.

Race headlines, hero copy and CTAs by default — this site is the cheapest place in the company to
test them. Ship 2–3 versions to live traffic (path split or a flag), read submissions, kill the
losers same day. Never A/B by opinion in a PR review.

How things work: Nath intake stores contact, voice and attachments. Privileged keys run
server-side; uploads are signed and scoped by UUID in the controlled bucket/path; the captured
form version is tied to consent.
Proof: a working submission and its receipt.
PII, uploaded media, persistence, privileged service access and production publication are dangerous boundaries: ask first and show proof.
Never use real visitor data in fixtures, screenshots, prompts or model review.
