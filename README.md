# BriefReady

Paste a client's project request. BriefReady labels each point **Confirmed**, **Unclear** or **Missing**, quotes the client's exact words, drafts an editable brief and checklist from confirmed details only, and writes a prioritised list of questions to send back.

**Live demo:** _add your deployed link here_
**Hackathon:** CodeAstra India 2026, Team CLOVER (solo: Krima Patel)

## Why

Requests like "Build a modern website quickly" leave out pages, features, content, deadline and what "done" means. Builders then guess. BriefReady shows the gaps instead of filling them in.

## How it works

1. The text is scanned with pattern rules for 11 decisions a builder needs: project type, pages, features, deadline, content owner, budget, platform, design direction, hosting, revisions, definition of done (plus audience and stated responsibilities).
2. A stated detail becomes **Confirmed**, with the exact phrase quoted and highlighted in the original text.
3. Subjective or open-ended wording ("modern", "ASAP", "etc.") becomes **Unclear**, with the reason.
4. A decision with no wording at all becomes **Missing**.
5. The brief and checklist use only Confirmed phrases; every other field reads **To be confirmed**.
6. Questions are ordered by how much each gap blocks the work (deadline and scope first).

The engine is deterministic and rule-based on purpose: it cannot invent facts, and every result can be traced to a phrase.

## Run locally

No build step, no dependencies.

```bash
git clone <your-repo-url>
cd briefready
# open index.html in a browser, or:
npx serve .
```

## Deploy

Static hosting works anywhere: Netlify (drag the folder onto app.netlify.com/drop), GitHub Pages (Settings, Pages, deploy from `main` / root) or Vercel.

## Tech

Single-file HTML, CSS and vanilla JavaScript. Clipboard API for copy, localStorage for the last pasted draft. No external requests, fonts, APIs or AI models.

## Privacy and security

- All analysis runs in the browser. Text is never uploaded or logged.
- User text is only ever inserted as text nodes or `textarea` values, never as HTML.

## Accessibility

Keyboard-operable tabs (arrow keys), visible focus, status shown by text and icon as well as colour, light and dark themes, reduced-motion support, responsive down to phone width.

## Known limitations

- Rule-based: unusual phrasing can be missed or mislabelled. The original text is always shown next to the result for checking.
- English requests only.
- Overlapping phrases are claimed by the first matching rule, so a phrase appears once.

## Roadmap (Round 3)

1. Editable vague-term list.
2. Client-reply loop: paste the client's answers to update items to Confirmed.
3. Export options.

## Disclosure

Built during the event with AI assistance (Claude by Anthropic) for code generation and review. No templates, external datasets or third-party libraries are used.
