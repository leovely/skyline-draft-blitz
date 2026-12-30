# AI_SHOWCASE — How Skyline Draft Blitz was built with an AI agent workflow

**Best AI-Powered Workflow Story — Skyline Draft Blitz**
Cloud9 × JetBrains: Sky's The Limit Hackathon 2026 · Category 3 (Event Mini Game)

| | |
| --- | --- |
| Live build | https://leovely.github.io/skyline-draft-blitz/ |
| Source (MIT) | https://github.com/leovely/skyline-draft-blitz |
| Demo video (1:39) | https://youtu.be/IdC2UmLsMGU |
| Devpost project | https://devpost.com/software/skyline-draft-blitz |

![Skyline Draft Blitz attract screen](screenshots/01-attract.jpg)

## 1. The problem

Two problems had to be solved at once.

**The booth.** A stranger walking past gives a booth about three seconds to earn their stop, and about thirty seconds of play before they walk away. So the game has to explain itself in three seconds, get a first-timer playing in five, and keep a queue moving. An ambiguous answer reads as a broken game and ends the visit. A kiosk has to survive people walking away mid-round, browsers that mute sound until the first tap, and venue wifi that dies at the worst moment.

**The category.** Category 3 asks for a mini game playable at a Cloud9 booth or event, with original names and artwork (no Riot Games assets), a public repository with a detectable open-source licence, a live demo, a sub-three-minute video and a methodology write-up.

The answer is **Skyline Draft Blitz**: a 30-second drafting arcade game. A coach calls a role — `MEDIC` — three operatives are on the table, exactly one fits. Tap it, it drops into your roster, the streak climbs, and the clock never stops. Thirty seconds later you have a score, a tier, a booth rank and a share card.

| Play (banned-role call) | Result | Booth leaderboard |
| --- | --- | --- |
| ![Play](screenshots/02-play-ban-call.jpg) | ![Result](screenshots/03-result-legend.jpg) | ![Leaderboard](screenshots/04-leaderboard.jpg) |

More screens: [share card](screenshots/05-share-card.jpg) · [staff / kiosk menu](screenshots/06-staff-kiosk.jpg)

## 2. How the AI workflow actually ran

The project was directed by **Kang Shinhye** and built by **Pickle**, a Claude-based AI assistant working as a terminal agent, in separate sessions with a human check between them.

| Step | Who | What actually happened |
| --- | --- | --- |
| Rules pass | AI agent, from the human's brief | Read the official rules and pulled out the constraints that change the build: original artwork only, public repo with MIT, live demo, video under three minutes, methodology write-up, bonus track. |
| Concept + spec | Human + AI agent | Category 3 (event mini game). One rule, 30-second round, no tutorial. The loop was fixed as a state machine before any code: attract → play → result → share → board. |
| Build | AI agent | Nine plain script files (`config`, `data`, `audio`, `board`, `ui`, `game`, `main`, `health`, `qr`), one `index.html`, one stylesheet. No framework, no bundler, no dependencies. |
| Deploy + play-test loop | AI agent | Deployed to GitHub Pages and played the live URL in a headless browser after every change, reading the console. More than a dozen iterations (the shipped `index.html` still carries `?v=14` / `?v=15` asset stamps). |
| Demo capture | AI agent | A Playwright script played one real 30-second round on the live build with actual pointer clicks and saved the nine frames used for the demo video. |
| Standalone repo + re-verification | AI agent, separate session | Created the public repository `leovely/skyline-draft-blitz`, moved the live build to its own GitHub Pages site, re-verified it (all assets 200, health errors 0, round start and reset OK) and corrected the documentation against the code. |

## 3. Three moments worth showing

### 3.1 The prompt that worked

The brief was one Korean message with two lines that shaped everything (translated):

> "Build a complete HTML5 web mini game for Category 3 (an event-booth mini game) … a booth visitor should be able to enjoy it intuitively within 30 seconds."
>
> "Never make a false claim of tool use — document honestly the AI workflow we actually used."

The first line became the design rule nobody broke: **one rule, one screen, 30 seconds**. Later calls deepen without a single new rule — `MEDIC` → `MEDIC · POWER 7+` → `MEDIC · POWER 7+ · BAN SCOUT` — and the decision window shrinks from 5.0 s to 2.4 s inside one round.

The hardest instruction that came out of the rules pass was **"exactly one legal answer per call"**. Picking three random cards and asking for "a MEDIC" can put two medics on the table, and at a booth that reads as a bug. So the generator runs backwards: it places the legal card first, then draws one same-role card that is deliberately too weak and a third card from another role (or, at the third step, the banned role, so the ban is never decorative). Randomness only fills slots that are already constrained, so no call can be ambiguous or impossible.

### 3.2 The bugs the verification loop caught

Nothing was trusted from a single read of the code. Each iteration deployed, opened the live URL, played the round and read the console. Real defects it caught:

- A CSS colour value with a stray token silently dropped a whole rule.
- "Clear board" re-seeded itself on the next render.
- SIM sample rows were slowly pushing real player runs off the 10-row leaderboard — fixed so a new real score replaces the weakest SIM row first.
- A card entrance animation could leave the cards stuck transparent when the browser throttled timers, which is fatal on a kiosk that sits idle between visitors.
- A card layout that was technically valid but visually empty — a tall panel with two lines of text at the bottom.

A later pass compared the docs against the code and caught documentation drift: the README's tier thresholds said 2,600 / 4,600 / 7,200 while `js/config.js` really sets 2,200 / 4,800 / 8,000, and the README listed six scripts where the build ships nine (`health.js` and the QR encoder were missing from the tree). Both were corrected before the standalone repository was published.

### 3.3 Changes rejected — and why

- **A shared server leaderboard.** Rejected: it needs a backend and a privacy story, and it breaks the offline requirement. The board is `localStorage`, top 10, three initials, nothing collected; the six sample rows are tagged **SIM** in the UI and can be switched off in the staff menu.
- **A 60-second round, or a life system.** Rejected: a queue cannot afford the first, and a life system would end a newcomer's run in seconds. "You cannot lose, you only run out of clock" — a wrong pick costs 2 seconds and resets the streak.
- **A fake scannable QR code.** An early build showed a labelled placeholder; the shipped build instead draws a real QR code from the booth URL with a self-contained canvas encoder — no library, no network call.
- **Claiming JetBrains tool use that did not happen.** Rejected — see §6.

## 4. What the closing loop verified

| Check | Result |
| --- | --- |
| Full round on the live URL with real clicks: start → pick → timeout → result → initials → board → share card → staff reset | works end to end |
| Console and unhandled errors over the whole session | **0**, recorded by the in-repo health bucket (`js/health.js`, `window.__skylineHealth`) so the claim is checkable |
| Tier calibration — 30-second automated runs at 0.62 s / 0.80 s / 1.05 s per pick | 18,755 / 13,092 / 8,394 points → thresholds set at 2,200 / 4,800 / 8,000 |
| Demo capture run (scripted real clicks) | 31 picks, 100% accuracy, best streak 31, **12,629 points, LEGEND, booth rank #1**, console errors 0 |
| Layout | 1920×945 booth TV capture and a 390×844 phone viewport (iframe). A physical-phone touch test was not possible in this environment — stated as a limitation, not hidden |
| Standalone repo after the move to its own GitHub Pages site | every asset 200, health errors 0, round start and staff reset OK |

## 5. What the AI did, and what the human decided

- **The AI earned its keep on clerical work.** Turning a seven-block rules page into a requirements checklist before writing code; keeping one module per concern; writing all nine script files and the docs; running the deploy → play → read-console loop; replaying the edge cases; and checking the documentation against the code.
- **The human made every call a visitor would feel.** The concept and the 30-second limit; one rule and no tutorial; a −2 second penalty instead of a lost life; the +300 roster bonus as a short goal inside the round; a share card that shows the roster you drafted; the SIM label; a real QR instead of a decorative one; and not claiming a JetBrains session that never took place. Those were argued, tested against the live build, and kept or changed.

## 6. Honest notes

- **JetBrains.** This build did not happen inside WebStorm, and neither Junie nor JetBrains Air was used. The repository is committed as a JetBrains project — `.idea/` (module, code style, VCS mapping) and `.run/` (two run configurations: a local static server and an open-in-browser launch) — so it opens in WebStorm or Rider as a ready workspace. That is a project scaffold, not an IDE session, and `JETBRAINS.md` records exactly what is committed and what an IDE pass would involve.
- **Not "AI wrote everything".** The concept, the constraints, the tone of the share card and the decision to keep the QR honest are human calls.
- **Original content.** All 15 operatives, 5 roles and every emblem are original to this project, and all sound is synthesised at runtime with the Web Audio API (no audio files). No Riot Games names, art, audio or other assets are used.
- **What this workflow is not.** It did not converge unattended. Without a verification pass that played the live build and read its console after every change, the first version would have shipped with a broken leaderboard and a CSS rule that never applied.
