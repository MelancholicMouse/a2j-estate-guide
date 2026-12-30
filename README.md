# Muslim Estate Administration Guide — Access to Justice Prototype

A guided, plain-language pathfinder that walks a family through Singapore's
Muslim estate administration process (Faraid, Inheritance Certificate, and
Letters of Administration). It asks 11 key decision-point questions one at a
time and then produces a tailored summary and recommended next steps.

> **Disclaimer:** This is a prototype for testing only. It provides general
> guidance, not legal advice.

## How it works

The app is a **single self-contained static page** — all logic (including the
generated summary) runs in the browser. No backend or build step is required.

- `index.html` — the entire app (markup, styles, and logic): landing page,
  the guided PathFinder, the roadmap and the Majoo chat panel
- The Form 162 filler is switched off for now: no card, link or route reaches it,
  but its code (`renderF162…`, `assets/form162-template.docx`, `assets/skin/card-form162.png`)
  is kept in `index.html` so it can be switched back on.
- `assets/skin/` — the site artwork: `landing.webp` is the whole landing page graphic (clickable regions are placed over it as percentages), the `m-*.webp` pieces are the same graphic cut up for phones, plus Majoo's avatar and the logo
- `assets/knowledge-base.md` — the vetted material the chatbot answers from
- `server.js` — optional tiny local web server for testing

## Run locally

Either open `index.html` directly in a browser, or serve it:

```bash
node server.js
# then visit http://localhost:8000
```

## Deploy

Because it is fully static, it can be hosted free on any static host:

- **Netlify** — drag-and-drop the folder, or connect this repo for auto-deploy
- **GitHub Pages** — Settings → Pages → deploy from the `main` branch (root)
- **Cloudflare Pages** — connect the repo

## Assistant chatbot

Majoo, the chat panel (bottom-right, opened from "Ask Majoo" or the "Chat with Majoo" card), runs in two modes:

- **Grounded (live):** the serverless function `api/chat.js` sends questions to a
  Claude model with a system prompt that embeds the vetted knowledge base
  (`assets/knowledge-base.md`, bundled via `api/knowledge.js`) and instructs it
  to answer **only** from that material. The front-end sends the recent
  conversation (`{ messages: [...] }`, last 20 turns) so the model remembers
  what the visitor has already said. Enable it by setting environment
  variables on the serverless host (e.g. Vercel → Project → Settings →
  Environment Variables):
  - `ANTHROPIC_API_KEY` — required. Your Anthropic API key.
  - `CHAT_MODEL` — optional. Defaults to `claude-haiku-4-5` (most cost-effective);
    set to `claude-sonnet-5` or `claude-opus-5` for higher quality.
- **Email me this chat:** the Email button in the chat panel sends the
  transcript to the address the visitor types, through `api/email.js` and
  [Resend](https://resend.com). It stays hidden-but-harmless until configured:
  - `RESEND_API_KEY` — required to switch emailing on.
  - `EMAIL_FROM` — optional sender, e.g. `Majoo at MajuLaw <majoo@majulaw.sg>`
    (the domain must be verified in Resend; use `onboarding@resend.dev` to test).
  Visit `/api/email` in a browser to check whether the key is visible.
- **Language:** the panel has an EN / BM switch. Majoo answers in Bahasa Melayu
  when BM is selected (or when the visitor writes in Malay), translating its
  explanation while keeping every fact from the English knowledge base. The
  choice is sent as `lang` with each request and remembered on the device.
- **Guided site tour:** on a visitor's first visit the landing page dims and a
  pop-up box with an arrow walks through Ask Majoo, the "How it works" panels,
  the PathFinder, the Roadmap, Form 162 and the privacy link. Taking or
  declining it is remembered on the device (`localStorage` key `majoo-tour`);
  it can be replayed from the footer link "Take the site tour" or the `#tour`
  hash. Steps and copy live in `TOUR_STEPS` in `index.html`.
- **Visitor statistics:** Vercel Web Analytics counts visitors and page views
  anonymously, without cookies. Switch it on in Vercel → Project → Analytics;
  the two script tags at the end of `index.html` send the counts. The script
  only exists on Vercel deployments, so it does nothing when the page is served
  locally.
- **FAQs:** the footer "FAQ" heading (and the "Frequently asked questions"
  link under it, or the `#faq` hash) opens an FAQ page in the roadmap's style,
  with each question as a card that opens on click and an Expand all toggle.
  The questions and answers live in `FAQS` in `index.html`.
- **Privacy Policy:** "Find out more" in the top strip, the footer Privacy
  Policy link and the `#privacy` hash open a pop-up with the team's Privacy
  Policy. The text lives in `index.html` (`#pvModal`); update the "Last updated"
  date whenever it changes.
- **Static fallback:** if no key is configured (or the site is served by a
  static-only host), the panel falls back to a scope-locked scripted assistant so
  the chat always works. Nothing breaks before the key is added.

To update what the grounded chatbot may say, edit `assets/knowledge-base.md`, then
regenerate the bundled copy:

```bash
python3 -c "import json;open('api/knowledge.js','w').write('module.exports = '+json.dumps(open('assets/knowledge-base.md').read())+';\n')"
```

The API key is only ever read server-side from the environment — it is never
included in the public page.

## Glossary

IC = Inheritance Certificate · SYC = Syariah Court ·
LOA = Letters of Administration · CPF = Central Provident Fund ·
MUIS = Islamic Religious Council of Singapore · Faraid = Islamic inheritance law
