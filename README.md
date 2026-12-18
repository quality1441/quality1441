# Mike · Software QA Engineer & Builder

I ship tools end to end: desktop helpers, browser games, game mods, live overlays, and small backends. My background is **software quality assurance**, so I care about reproducible installs, clear docs, and products people can actually run. I use **AI coding agents** to accelerate implementation and exploration, then apply the same QA bar I would on any teammate’s work.

**Focus:** full-stack product work, browser games, creator tooling, lightweight streaming tools for smaller creators, Windows-first apps, and community-facing features for games and live streams.

<p>
  <a href="https://mygamemylifeproductions.com/"><img src="https://img.shields.io/badge/Portfolio_site-MGML-111111?style=for-the-badge" alt="My Game My Life Productions" /></a>
  <a href="https://www.youtube.com/channel/UCt54IF_LhyLHAQbf1pB2BSA"><img src="https://img.shields.io/badge/YouTube-QAulityTV-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://qaulity.s.gy/github"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://www.patreon.com/cw/Qaulity/membership"><img src="https://img.shields.io/badge/Patreon-Support-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon" /></a>
</p>

[GitHub](https://github.com/quality1441) · [MGML](https://mygamemylifeproductions.com/) · [Discord](https://qaulity.s.gy/github) · [YouTube](https://www.youtube.com/channel/UCt54IF_LhyLHAQbf1pB2BSA)

---

## What I bring

| Area | How it shows up in my work |
|------|----------------------------|
| **QA mindset** | Debug tooling, operator dashboards, local-first installs, human-gated TestRail writes, explicit test seats and feedback loops |
| **Product ownership** | Idea → ship → docs → Steam Workshop / Nexus / GitHub Pages / Vercel / Cloudflare |
| **Full-stack range** | C# game mods and .NET servers, TypeScript/JS web apps, Python media and OBS tooling |
| **Real users** | Stream overlays, challenge wheels, leaderboards, and mods used by players and creators |
| **Ops literacy** | Cloudflare Workers + D1 + Durable Objects, GitHub Pages, PowerShell deploy scripts, Windows packaging |
| **Auth & identity** | Google sign-in and OAuth wired across web apps, Workers, and creator tools (with guest paths when useful) |
| **AI-accelerated delivery** | Use coding agents to draft, explore, and speed iteration while I own architecture, testing, and what ships |

---

## Skills in practice

**Languages:** C# · TypeScript · JavaScript · Python · HTML/CSS · PowerShell  
**Platforms & runtimes:** .NET · Node.js · Vite · Next.js · browser static sites · Windows desktop helpers  
**Backend & data:** Cloudflare Workers · D1 · Durable Objects · WebSockets · local HTTP services  
**Auth:** Google Identity Services · OAuth 2.0 (web clients) · ID-token verify via JWKS · session cookies · YouTube Data API OAuth  
**QA toolchain:** Jira · TestRail · Playwright · Claude plugins / skills · human-in-the-loop importers  
**Media & creator stack:** ffmpeg · yt-dlp · faster-whisper · OBS WebSocket · Streamer.bot · Discord webhooks/bots  
**Delivery:** GitHub Pages · Vercel · Cloudflare Workers · Steam Workshop · Nexus Mods · release zips + installers  
**Practices:** reverse-engineered game hooks (Harmony-style mods), config GUIs, docs-first setup, privacy-minded local processing, AI-assisted implementation with human review

---

## Featured work

### Latest: Poolland

Browser 8-ball with silly cues, custom physics, and online rooms. My most recent full-stack game project.

**Play:** [poolland.qaulity1441.workers.dev](https://poolland.qaulity1441.workers.dev/)

| | |
|--|--|
| **Live** | Hot-seat and online room codes on Cloudflare (static assets + Durable Object room server) |
| **Stack** | TypeScript, Vite, WebSockets, Cloudflare Workers / Durable Objects for rooms, accounts, and stats |
| **Play** | Data-driven cues, aim prediction, english, pocket modes, table themes, Poolside Radio, career stats |
| **Online** | Server-authoritative sim/rules, deterministic reconciliation, Google sign-in + cloud progress |
| **Craft** | Typed rules engine with tests, shared client/server physics, production deploy docs |

### QA Autopilot (in progress)

End-to-end **QA engineer workflow** that connects **Jira → Claude → TestRail → Playwright**, with a person confirming every write to TestRail.

| Piece | Role |
|-------|------|
| **Claude plugin** | Watches “ready for testing” tickets, drafts cases from ticket + team scoping rules, packages CSV / run file / PDF |
| **Monitor task** | Scheduled read-only Jira watcher (no auto-comments, transitions, or TestRail writes) |
| **Local TestRail importer** | Preview screen, then create cases and a run only after human confirm |
| **Optional analytics** | Score cases for automation worthiness; draft Playwright UI tests for the best candidates |

Design principles: drafts stay drafts until a tester runs them with evidence; settings are blank/sanitized for each org; AI accelerates the repeatable middle of QA work without removing judgment.

### In progress: lightweight VTuber tool

Building a **lighter-weight VTuber / avatar streaming option** aimed at smaller content creators who find common VTuber stacks too heavy for their machines or workflows. Goal: keep the useful tracking and OBS-friendly output, drop the bloat, and stay practical on modest PCs.

Status: active development. Public demo link will be added when there is a build others can run.

### Creator & media tools

| Project | Stack | Outcome |
|---------|-------|---------|
| **[60 Second Clip Creator](https://60scc.vercel.app/)** | TypeScript, Python, ffmpeg, Whisper | Local Windows Shorts pipeline: download, transcribe, caption, 9:16 export; Google sign-in + YouTube OAuth upload; early-access site on Vercel |
| **[Quality Stream Kit](https://github.com/quality1441/quality-stream-kit)** | Python, JS, OBS, Streamer.bot | Local OBS starter kit: combined Twitch/YouTube chat, alerts, rewards, ending credits, config GUI |
| **[Stream the Spire](https://github.com/quality1441/stream-the-spire)** | C#, .NET, HTML/JS overlay | Live card/relic/potion toasts for Slay the Spire 2 streams (game mod + local server + OBS browser source) |

### Live web apps

| App | Live demo | What it demonstrates |
|-----|-----------|----------------------|
| **Poolland** | [Open](https://poolland.qaulity1441.workers.dev/) | Silly-cue 8-ball, online rooms, Google auth, Cloudflare Workers + Durable Objects |
| <img src="assets/spindle-challenge-wheel.png" alt="" width="28" height="28" /> **Spindle Challenge Wheel** | [Open](https://quality1441.github.io/challenge-wheel/) | Multi-game challenges, daily UTC draws, Google sign-in + synced settings via Worker, Discord daily posts, OBS-friendly static site |
| <img src="assets/spindle-stream-wheel.svg" alt="" width="28" height="28" /> **Spindle Stream Wheel** | [Open](https://quality1441.github.io/spindle/) | Transparent OBS overlay, wheel/card/deck views, localStorage sets |
| **Spire Folio** | [Open](https://quality1441.github.io/spire-folio/) | Versioned Slay the Spire 2 image catalog for overlays and editors |
| **Infinite Ascent Leaderboard** | [Open](https://quality1441.github.io/infinite-ascent-leaderboard/) | Public boards + Worker/D1 API, OG share cards, Google-gated operator dashboard (allowlisted emails) |
| **Mutations Scorecard** | [Repo](https://github.com/quality1441/mutations-scorecard) | Compare mutation loadouts and ascent runs in the browser |

### Game mods (shipped to players)

Unofficial fan work for *Slay the Spire 2* (Mega Crit). Not affiliated with or endorsed by Mega Crit.

| Mod | Role | Get it |
|-----|------|--------|
| **Mutations** | Custom Run modifier: permanent buffs and flaws | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3755226705) · [Nexus](https://www.nexusmods.com/slaythespire2/mods/1318) |
| **Infinite Ascent** | Continue past Act 3 with escalating maps and scoring | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3775496400) · [Nexus](https://www.nexusmods.com/slaythespire2/mods/1339) |
| **Safeguard Ascent** | Ward-based climb demo built on Mutations | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3843944289) |
| **Neow's Workbench** | Debug and balance tools for STS2 | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3797147271) |
| **Hidden Map** / **Rolling Boulder → Potato** | Smaller public C# mod samples | [hidden-map](https://github.com/quality1441/sts2-hidden-map) · [potato](https://github.com/quality1441/sts2-rolling-boulder-to-potato) |

---

## Google auth across products

I reuse a familiar Google identity pattern so accounts stay consistent for creators and operators:

| Project | How Google shows up |
|---------|---------------------|
| **Challenge Wheel** | Google Identity Services → Worker verifies ID tokens (JWKS) → session cookie → per-user settings sync |
| **60 Second Clip Creator / Cutline** | Google continue / sign-in for the web app; separate YouTube OAuth for upload |
| **Poolland** | Google Sign-In on [the live game](https://poolland.qaulity1441.workers.dev/), guest names always available; cloud progress / Durable Objects path |
| **Infinite Ascent Leaderboard** | Allowlisted Google accounts for the operator audit dashboard (no Firebase) |

Guests still work where the product should stay frictionless. Secrets stay off the client; public OAuth client IDs and server-side verification where it matters.

---

## Other details that matter for hiring

- **OBS-first UX:** transparent overlays, local `127.0.0.1` servers, Streamer.bot packs, and docs written for real stream setups
- **Combined chat:** Twitch and YouTube in one on-stream surface (Quality Stream Kit)
- **Community ops:** Discord daily challenge automation, Steam Workshop + Nexus release paths, early-access tester seats with feedback expectations
- **Windows packaging:** installers, helpers, PowerShell/cmd launchers, and “run it on your PC” product shapes
- **Edge stack:** Workers, D1, Durable Objects, OG image/share cards for social unfurls
- **Family studio:** [My Game, My Life Productions](https://mygamemylifeproductions.com/) sites and channels (gaming, outdoors, reviews) as the distribution side of the same builder habit

---

## How I work

- **Ship something runnable.** Prefer a Pages site, Workshop build, or Windows helper over a slide deck.
- **Local-first when it matters.** Creator media and stream tools keep files and tokens on the machine when possible.
- **Auth without locking people out.** Google for sync, uploads, and operator gates; guests where play should stay easy.
- **Docs are part of the product.** Setup guides, config GUIs, help pages, and install scripts ship with the feature.
- **Own the loop.** Design, implement, test with real streams/games, patch from feedback, then package again.
- **Use AI to go faster, not to skip judgment.** Coding agents help with scaffolding, refactors, research, and first drafts. I set the product goals, review diffs, write or tighten tests, and decide what is good enough to ship.

---

## AI as a force multiplier

I treat AI the same way I treat any powerful tool in a QA-minded workflow: accelerate the boring and exploratory parts, keep humans accountable for quality.

- **Accelerate:** boilerplate, UI variants, docs drafts, research across APIs, and multi-file refactors
- **Pair on hard problems:** game rules, physics edge cases, WebSocket sync, packaging and install scripts
- **Keep the bar:** I still verify behavior, catch regressions, and refuse “looks right” without a runnable check
- **Product AI vs coding AI:** media features may use local models (for example Whisper) where they serve the user; agent help is for building the product, not a substitute for product sense

---

## Currently building

- **QA Autopilot:** deepen the Jira → Claude → TestRail → Playwright loop with safer defaults and clearer install docs
- **Lightweight VTuber replacement:** lower-overhead avatar streaming for smaller creators who cannot spare a full heavyweight VTuber stack while gaming or producing
- **Poolland:** keep [the live build](https://poolland.qaulity1441.workers.dev/) improving (online play, accounts/stats, cue progression)
- Expanding creator tooling (clipping, captions, stream kits) with clearer installs and early-tester feedback
- Keeping STS2 mods and Spire Folio current as the game patches

---

## Exploring / learning in public

- AI inside real QA processes (Jira, TestRail, Playwright) with human gates on every write
- Performance-minded realtime apps (tracking, overlays, games) that stay usable on modest hardware
- Deeper TypeScript product architecture (Vite apps, typed rules engines, authoritative multiplayer)
- Edge backends (Workers, D1, Durable Objects, share-card generation)
- Effective AI-assisted development: prompts, review habits, and when *not* to trust generated code

Forks such as VoiceStudio / voicebox are reference explorations, not my primary portfolio pieces.

---

## Contact

Open to **software engineering**, **QA automation**, and **full-stack / tooling** roles where shipping real products matters.

- Site: [mygamemylifeproductions.com](https://mygamemylifeproductions.com/)
- GitHub: [github.com/quality1441](https://github.com/quality1441)
- Discord: [qaulity.s.gy/github](https://qaulity.s.gy/github)
- Play Poolland: [poolland.qaulity1441.workers.dev](https://poolland.qaulity1441.workers.dev/)
