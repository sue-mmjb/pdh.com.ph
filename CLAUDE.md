# PDH Website Prototype — project rules

Website prototype for **Parañaque Doctors Hospital (PDH)**, a private hospital in Parañaque City, Philippines, and a member of Metro Pacific Health. Iozera delivers a working site at the first meeting instead of a proposal. The site must look finished, work on a phone first, and be reusable as a template for other hospitals.

Source of truth: `context/PDH_Claude_Code_Brief.md`. Supporting material: `context/PDH_Website_Text_Only.txt` (homepage scrape) and `context/full-site-crawl/` (413-page crawl of pdh.com.ph, 25 Nov 2026, including 288 doctor pages).

## Hard rules

- **NEVER invent facts.** No made-up doctor names, HMOs, prices, hours, phone numbers or services. Use only what the context files state. Where something is missing or inconsistent, keep a `<ToConfirm note="…" />` in the markup (it renders nothing) and log it in `CONFIRM.md`.
- **The ER number is not confirmed by PDH.** The Emergency button must appear on every page (header, mobile bottom bar, Kriss panel, footer). Visible `[TO CONFIRM]` markers were switched off site-wide on 25 Nov 2026 at Sue's request (`src/components/ToConfirm.astro`, `visible = false`); open items are tracked only in `CONFIRM.md`.
- Spell the name **"Parañaque Doctors Hospital"** — no apostrophe.
- Do not state a DOH hospital level anywhere on the site (Sue, 25 Nov 2026) until PDH confirms it; `site.dohLevel` is null on purpose.
- **No analytics, tracking pixels, cookies or third-party scripts.** The only scripts are small inline first-party ones (menu toggle, Kriss panel toggle, doctor filter, form stub, theme memory) and GSAP, which is installed from npm and bundled into the site at build time — never loaded from a CDN, never phoning home. Google Fonts are not used either; fonts are system stacks. Animations are skipped when the visitor prefers reduced motion. Decision confirmed by Sue on 25 Nov 2026: keep GSAP bundled locally; do not replace it with CSS-only motion unless PDH rules out libraries.
- **Video.** PDH's Alagang PDH Ako video (Vimeo 1071704173) sits on the homepage as a click-to-load poster: the Vimeo player iframe (with `dnt=1`) is created only after the visitor presses Play, so the page itself loads nothing from Vimeo. Decided by Sue on 25 Nov 2026. Self-host the MP4 if PDH supplies it.
- **No request form for now.** PDH's feedback (25 Nov 2026) asked that booking use approved hospital channels only; `/book/` lists call, Messenger, email and Admitting. If a form returns, it collects only name, contact details, preferred channel and service needed, never symptoms or medical history, and sends nothing.
- **Mascot.** PDH's mascot is the Kriss launcher avatar only (`public/brand/pdh-mascot-face.webp`); it is not used in the hero (feedback, 25 Nov 2026).
- **KRISS assistant.** The mascot launcher opens the KRISS chat widget (`site.links.krissWidget`: `https://chat.krissai.app/js/chat.js` with PDH's project id and key), supplied by Sue on 7 Dec 2026; this replaces the earlier placeholder and the framed chatbot page. The script is injected only when the visitor first presses the launcher, so the page itself loads nothing from outside; the widget's own bubble is hidden so ours is the only launcher (`src/components/Kriss.astro`). This is the one third-party script allowed on the site. Do not build a second chatbot in this repo or script fake replies.
- **No AI-generated photos of doctors or people.** Use only images PDH supplies in `assets/`; otherwise the labeled `<Placeholder />` component.
- **Do not hotlink** images or files from pdh.com.ph. Links to article pages on pdh.com.ph are fine.
- Build only what is listed in the brief. No CMS, login, dark mode or extra features.
- Ask before deleting files, installing global packages, or doing anything outside this folder. **Never deploy.**

## Facts policy

- Every hospital fact lives in `src/data/*.json`, never in page markup. Swapping the data files produces another hospital's site.
- Each data file has a `_note` saying where its content came from. Values the current site does not confirm carry `confirmed: false` or `sample: true`.
- Content the current site lacks (packages, preparation notes, HMO process steps, PhilHealth steps) is a labeled sample: wrap it with `<Sample />` on the page.
- `src/data/doctors.json` is generated: run `npm run extract` to rebuild it from the crawl. Do not hand-edit it. Doctor photos come from `src/data/doctor-photos.json` (slug → `/doctors/<slug>.webp`), which the extract script merges; the files in `public/doctors/` are the photos PDH publishes on its own doctor pages, nothing else.
- When PDH confirms an item, update the JSON, remove the marker, and tick it off in `CONFIRM.md`.

## Stack

- Astro 5, static output (`astro build` → `dist/`), no client-side framework. Sitemap via `@astrojs/sitemap`.
- One design, "Calm Platform" (direction taken from terminal-industries.com: look only — floating pill nav, light grey bands, large calm type, rounded cards, black primary and PDH orange accent; no frame-sequence hero, scroll hijack or trackers). Tokens live in `:root` in `src/styles/global.css`; the homepage is `src/components/home/Home.astro`. The earlier three-option prototype (A Minimal Editorial / PDH brand, B Warm Care, C Bold Modern) was retired on 25 Nov 2026 at Sue's request.
- Feedback round 3 (27 Nov 2026): services are grouped by patient need (`categories` and each service's `category` in `src/data/services.json`), with floors shown on the cards and as a secondary "find it by floor" list. The animated heart/ECG heading line is retired site-wide; do not bring it back. The desktop header carries the seven nav links plus Emergency and Book only; Call and Messenger live on the Contact page and the phone bottom bar. The homepage hero photo was the doctor-with-patient photo until 7 Dec 2026, when Sue supplied the PDH lobby photo (`public/photos/hero-lobby.webp`) and asked for it as the hero; the people photos stay in the strip directly under it.
- Calls to action (28 Nov 2026, Sir Tim's brief): orange is reserved for the one primary action on a screen (Book an appointment); searches and other actions are teal or outline. Every page ends with the shared `NextStep` band (primary action, a second quieter one, a trust line and a patient quote from `site.cta`). The homepage carries the `VisitPlanner` tool (choices in `services.json` → `planner`); it is logistics only, never symptoms, and stores nothing. Not applied on purpose: pop-ups, exit-intent offers, personalised content, A/B tests and analytics (they need tracking, which the rules above forbid), WhatsApp/Viber buttons (PDH publishes no such numbers) and any invented proof or urgency.
- Homepage hero (7 Dec 2026): a dark-stage hero with a Filipino greeting, a handwritten "feels like home" headline and a live "doctors today" strip was tried and withdrawn the same day at Sue's request, because it followed another Iozera concept site (pdh-concept.vercel.app) that is not this one. Keep our own hero: light stage, "PDH is a pillar of Trust", the lobby photo and the two searches. Do not borrow that site's headline, greeting or layout. The footer's bottom-right corner carries the "How Was Our Service?" button and the NPC seal (background removed, `/photos/npc-dpo-seal.webp`) on every page.
- Motion (7 Dec 2026, from the Rolls-Royce/AKQA UI reference Sue supplied, toned down for a hospital): photo backdrops lag the scroll (`data-parallax` on the homepage hero, every page-top photo on desktop, and the patient-story band over the PDH façade; engine in `src/scripts/cards.ts`). Only that and slow, staggered reveals are borrowed; the reference's dark palette, ultra-light type, 100vh sections and 15-word limit are not, because patients need the searches and facts up front. The KRISS chat opens as a compact window at the bottom right above the floating mascot launcher (size and position set by overrides in `global.css`).
- Commands: `npm run dev` (http://localhost:4321), `npm run build`, `npm run preview`, `npm run extract`.
- Site URL in `astro.config.mjs` is a placeholder until PDH chooses a domain.

## Quality bar

WCAG 2.2 AA contrast, keyboard navigation, alt text (placeholders carry `aria-label`), 44px minimum tap targets, semantic HTML, one URL per service and per doctor, schema.org `Hospital` JSON-LD on every page using confirmed facts only, `Physician` JSON-LD on doctor profiles. Check pages at 375px and 1440px.
