# ApplySmart — unofficial Handshake student prototype
A single job-detail flow that surfaces posting activity and employer responsiveness, prepares job-specific documents, and records external applications. All people, employers and metrics are fictional. No account connection or real application submission.

## Run
Open index.html in a browser, or run `python -m http.server 8000` in this directory and visit http://localhost:8000. No dependencies or API keys. Publish with GitHub Pages by uploading the files to a public repository and enabling Pages from the main branch root.

## Product rationale
Student-reported friction: external redirects, lack of employer replies, questionable posting validity, and the effort of tailoring documents even for Quick Apply. The prototype puts these in one pre-application workflow rather than building separate products. Confirm the feature gap and visual match against the current student interface before submission.

## AI collaboration
ChatGPT generated the initial implementation and documentation from the student's problem statement. Proposed agent rules for the student to review: use fictional data only; never invent qualifications; keep scope to one flow; review generated code and test each interaction before publishing. An initial AI concept used a fake-job detector; the implementation instead uses posting activity signals because a signal cannot prove legitimacy. The student should review this decision and document their own acceptance or changes.

## Technical choice and assumptions
Plain HTML/CSS/JavaScript avoids build dependencies and simplifies static hosting. Job records and profile evidence are hard-coded; localStorage stores per-job saved state, drafts and submission dates. Cover letters use deterministic templates rather than a real AI API. Responsiveness metrics and posting confirmation are simulated; real deployment would require verified data, sample-size safeguards and privacy review. Follow-up dates are suggestions, not scheduled notifications. Navigation is contextual, not a full site. The visual design is an approximation pending a privacy-safe screenshot of the real student page.

## Manual acceptance checks (not yet browser-tested)
Search for Data Analyst; select it; verify external method and low response rate. Generate a letter, edit it, download it and refresh to verify persistence. Download resume suggestions and verify no unsupported skills are claimed. Record submission, check follow-up date, undo. Switch to Cedar Labs and verify unknown metrics. Test mobile width and private-window public deployment. Capture a cover screenshot and compare with the real page after redacting personal details.

## Visual reference
Version 2 follows the supplied student jobs screenshot: two-column layout, white background, dark application button and At a glance section. All job content remains fictional. The screenshot is cropped, so the header is an approximation. Browser testing and public deployment remain outstanding.

## Version 3
Full sidebar and search layout based on the second reference screenshot. Search, saved view, sorting and application confirmation banner work; surrounding navigation and filter chips are visual context only. Jobs toolkit Beta overlap still needs student verification.
