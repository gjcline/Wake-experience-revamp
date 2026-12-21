# Wake: handoff for new chats

Read this first, then README.md (layout, commands) and ARCHITECTURE.md (how the game works).
This file holds what those don't: how we work, what's been decided, and what's still open.

## What this is

The Wake Experience is a playable sales demo that replaces a product demo. It's live at
**experience.wakepe.com**. A prospect plays one Monday morning at a generated company on their
own (Round 1), then the same morning with Wake built into their ERP (Round 2). They watch both
leadership meetings play out, see the week that follows, and get a score and report. Afterwards
they can watch Wake in other situations: calls with a lender, the board, a supplier, a buyer.

Wake's pitch: it doesn't replace your ERP. It reads everything the business already runs on
(ERP, email, calendar, texts) and hands over ranked insights with evidence, an owner and a check,
before anyone asks.

## How we work

- Repo: `gjcline/Wake-experience-revamp`. Vercel auto-deploys `main` to experience.wakepe.com.
- Work on a branch. **Merge to main only when Grant says "merge".** Merging means a fast-forward push:
  `git fetch origin main && git merge-base --is-ancestor origin/main HEAD && git push origin HEAD:main`.
  If main moved (teammates open PRs too), merge origin/main into the branch, rebuild, then push.
- Before every push: `npm install` (fresh containers need it), `npm test` (18 pass), `npm run build`,
  and commit the rebuilt `dist/` (it's committed on purpose).
- After merging, confirm the Vercel deploy for that commit reaches READY
  (project `prj_IjFXQaXPsMPra696IfxnEsXehipR`, team `team_Net6UoHMp16UdRmGna2LnzsC`).
- Grant tests in the browser and sends screenshots plus short notes. Act on them directly and use
  your best judgement on wording. Ask only when a choice genuinely matters.
- Keep README.md and ARCHITECTURE.md current when behavior changes.
- No build framework: vanilla JS ES modules, bundled by esbuild (`build.mjs`). Don't add React or shadcn.
  Port design references natively.
- Everything a player sees comes from a seed (`?seed=123` replays a company). Use the hash helpers,
  not new random draws, so existing seeds stay stable.

## Settled decisions (don't undo without asking)

**Look**
- Between-action screens use the dark "ink" look: monochrome cards in corner brackets,
  mono labels, headings with one muted run, the living pixel office faint behind.
  Code is in `src/ui/ink.js` and `src/ui/ink.css`, scoped per screen.
  - This covers the title, signup, setup, picker, step cards, guide, Wake-at-work, meeting and call
    intros and playback, result, week, and final score.
  - New screens should match.
- Use the Wake logo, not the word "Wake", in app spots.
- Decorative arrows use CSS `content: '\2192' / ''` so they stay out of accessible names
  (the tests rely on this).

**Start and intro**
- The Start screen says "Welcome to the Wake Experience".
- The intro video (`media/wake-intro.mp4`/`.webm`, about 16s) opens on the Start-button burst and
  crossfades in over the Start screen. The surround is black while it plays. No auto-fullscreen.
- The title screen is only: the logo, "The Wake Experience", Play, "Rewatch intro video", and
  a blinking "Press Enter".

**Game content**
- Names are plain, common American names (pools are in `src/content/scenario.js`, plus banks,
  buyers and suppliers in `src/engine/moments.js`).
- The two meetings must not be drastically different in shape. The difference is that with Wake you
  answer in the room; on your own, questions become follow-ups.
- Round 1 clock: it runs during the tutorial. Round 2 clock: it starts silently after its tutorial.
- ERP wording: "such as NetSuite, QuickBooks, Sage, Dynamics, etc." Call it just "ERP", not "Sample ERP".

**Picker and report**
- Picker ("See Wake in action"): the leadership meeting is "Start here". The four calls sit under
  "Additional options", visible but locked ("After your score").
- The report's "Wake in action elsewhere" section: watched moments are greyed with "✓ Watched" and
  "Watch again". An extra moment returns straight to the report.
- The end of the game asks "Do you already have a meeting scheduled?". The answer can be changed.
- The player's name shows on the score page ("Prepared for…"), the Friday card and the report.

## Backend and ops

- `/api/track` stores runs in Vercel Blob (`runs/<id>.json`).
- `/dashboard` is the team's private runs dashboard. It needs `DASHBOARD_KEY`. The value is in
  Vercel env; never commit it.
- `/api/cal` is the Cal.com booking webhook. The booking link carries `metadata[runId]`, so
  bookings land next to their run. `CAL_WEBHOOK_SECRET` is optional.
- `/api/report` emails the player their report via Resend.
  - It sends only to the run's stored email, once per run, with at most 3 per address per day,
    using a fixed template.
  - It's live: `RESEND_API_KEY` is set in Vercel (Production, Sensitive) and wakepe.com is verified
    in Resend. A test send worked.
  - Optional settings: `REPORT_FROM` (default `Wake <experience@wakepe.com>`), `REPORT_BCC`,
    `REPORT_REPLY_TO`.
- Env vars live in Vercel: `BLOB_READ_WRITE_TOKEN`, `DASHBOARD_KEY`, `WAKE_BOOK_URL`, `RESEND_API_KEY`,
  and optionally `CAL_WEBHOOK_SECRET`.
- Never paste secrets into chat or commit them. Grant adds keys in Vercel directly.
- `vercel.json` carries security headers and a CSP (from a teammate's PR). Check new external
  resources against it.

## Marketing demo videos

These were recorded from the live game for the main Wake site, with no audio and the guide hidden
in the newer cuts:
- hero (55s)
- full walkthrough (2:53)
- computer-only (1:38)
- Wake-focused (1:12)
- a 20s loop for autoplay: insights → source trace → KPI Wake column → labeled Gmail →
  "Send to Wake" in Messages

How they were recorded:
- Playwright drives headful Chromium under Xvfb at 1920×1080. ffmpeg x11grab captures it.
- An injected fake cursor shows the mouse. The top game bar is cropped out, so output is 1920×1016.
- `/api/**` was mocked.
- The scripts lived in a session scratchpad and weren't committed. Rebuild the approach if you
  need new cuts.
- Embed on the site with `<video autoplay muted loop playsinline>`.

## Open / optional

- Do a real Cal.com booking end to end and confirm it shows on the dashboard.
- Play through on a phone.
- Refresh `media/og.jpg` (the share preview still shows old title text).
- Demo video tweaks, if wanted:
  - hide "You never opened this in Round 1" in the trace drawer
  - make an exact 16:9 or a vertical cut
- Dashboard idea: a view of where players drop off.
- Optional: mark `BLOB_READ_WRITE_TOKEN` as Sensitive in Vercel.
