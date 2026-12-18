# Mike · Software QA Engineer & Builder

**I ship tools people can run.** Games, game mods, stream overlays, creator apps, and QA workflows.  
I use AI coding agents to accelerate my work but I still own architecture, tests, and what ships.

<p>
  <a href="https://www.twitch.tv/qaulitytv"><img src="https://img.shields.io/badge/Twitch-Live-9146FF?style=for-the-badge&logo=twitch&logoColor=white" alt="Twitch" /></a>
  <a href="https://www.youtube.com/channel/UCt54IF_LhyLHAQbf1pB2BSA"><img src="https://img.shields.io/badge/YouTube-QAulityTV-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://www.patreon.com/cw/Qaulity/membership"><img src="https://img.shields.io/badge/Patreon-Support-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon" /></a>
  <a href="https://qaulity.s.gy/github"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://mygamemylifeproductions.com/"><img src="https://img.shields.io/badge/MGML-Site-111111?style=for-the-badge" alt="My Game My Life" /></a>
</p>

[Site](https://mygamemylifeproductions.com/) · [Discord](https://qaulity.s.gy/github) · [YouTube](https://www.youtube.com/channel/UCt54IF_LhyLHAQbf1pB2BSA) · [Play Poolland](https://poolland.qaulity1441.workers.dev/)

**Jump:** [Featured](#featured-projects) · [Live apps](#live-apps) · [STS2 mods](#slay-the-spire-2-mods) · [Skills](#skills) · [Google auth](#google-auth-across-products) · [How I work](#how-i-work--ai) · [Building](#currently-building) · [Contact](#contact)

---

## Featured projects

### 1) Poolland · live browser game

<img src="assets/poolland-logo.svg" alt="Poolland" height="40" />

Silly-cue 8-ball: hot-seat + online room codes.

| | |
|--|--|
| **Play** | [poolland.qaulity1441.workers.dev](https://poolland.qaulity1441.workers.dev/) |
| **Stack** | TypeScript · Vite · WebSockets · Cloudflare Workers / Durable Objects |
| **Highlights** | Custom physics · typed rules + tests · Google sign-in · cloud progress · Poolside Radio |

---

### 2) QA Autopilot · Jira → Claude → TestRail → Playwright

End-to-end **QA engineer workflow**. A person confirms every write to TestRail.

`Jira` → `Claude` → `TestRail` → `Playwright` (optional)

| Step | Role |
|------|------|
| **Jira** | Monitor finds tickets in ready-for-testing |
| **Claude** | Drafts cases from ticket + team rules |
| **TestRail** | Local importer after human preview |
| **Playwright** | Optional: score cases, draft UI tests |

Drafts stay drafts until a tester runs them with evidence. Settings ship blank/sanitized per org.

---

### 3) Spindle Challenge Wheel · live stream tool

<img src="assets/spindle-challenge-wheel.png" alt="Spindle Challenge Wheel" height="40" />

Multi-game challenge spins for OBS / browsers.

| | |
|--|--|
| **Open** | [quality1441.github.io/challenge-wheel](https://quality1441.github.io/challenge-wheel/) |
| **Highlights** | Daily UTC draws · Google auth + settings sync · Discord dailies · 25+ games |

---

### 4) Stream the Spire · STS2 stream overlay

Live card, relic, and potion toasts for **Slay the Spire 2** streams. Game mod talks to a local server; OBS shows a transparent browser overlay.

| | |
|--|--|
| **Repo** | [github.com/quality1441/stream-the-spire](https://github.com/quality1441/stream-the-spire) |
| **Stack** | C# · .NET local server · HTML/JS OBS overlay |
| **Highlights** | Image/text toast modes · layout config · Windows release zip |

---

### 5) Lightweight VTuber tool · in progress

Lower-overhead avatar streaming for **smaller creators** who cannot spare a heavyweight VTuber stack while gaming or producing. Public demo link lands here when a runnable build is ready.

---

## Live apps

<table>
<thead>
<tr>
<th align="left" width="28%">App</th>
<th align="left" width="22%">Try it</th>
<th align="left" width="50%">What you get</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="assets/poolland-logo.svg" alt="" height="20" /> <strong>Poolland</strong></td>
<td><a href="https://poolland.qaulity1441.workers.dev/">Play</a></td>
<td>Silly-cue 8-ball with hot-seat and online room codes</td>
</tr>
<tr>
<td><img src="assets/spindle-challenge-wheel.png" alt="" height="20" /> <strong>Challenge Wheel</strong></td>
<td><a href="https://quality1441.github.io/challenge-wheel/">Open</a></td>
<td>Multi-game challenge spins, daily UTC draws, Google settings sync</td>
</tr>
<tr>
<td><img src="assets/spindle-stream-wheel.svg" alt="" height="20" /> <strong>Stream Wheel</strong></td>
<td><a href="https://quality1441.github.io/spindle/">Open</a></td>
<td>Transparent OBS overlay with wheel / card / deck views</td>
</tr>
<tr>
<td><img src="assets/60scc.svg" alt="" height="20" /> <strong>60 Second Clip Creator</strong></td>
<td><a href="https://60scc.vercel.app/">Open</a></td>
<td>Local Shorts pipeline with captions and YouTube OAuth upload</td>
</tr>
<tr>
<td><img src="assets/sts2-capsule.jpg" alt="" height="18" /> <strong>Spire Folio</strong></td>
<td><a href="https://quality1441.github.io/spire-folio/">Open</a></td>
<td>Slay the Spire 2 art catalog by game version</td>
</tr>
<tr>
<td><img src="assets/mod-infinite-ascent.jpg" alt="" height="20" /> <strong>Infinite Ascent Leaderboards</strong></td>
<td><a href="https://quality1441.github.io/infinite-ascent-leaderboard/">Open</a></td>
<td>Public top boards, share cards, Worker + D1 backend for Infinite Ascent runs</td>
</tr>
<tr>
<td><img src="assets/sts2-capsule.jpg" alt="" height="18" /> <strong>Stream the Spire</strong></td>
<td><a href="https://github.com/quality1441/stream-the-spire">GitHub</a></td>
<td>STS2 card / relic / potion toasts for OBS (mod + local server + overlay)</td>
</tr>
</tbody>
</table>

**Also public:** [Quality Stream Kit](https://github.com/quality1441/quality-stream-kit) · [Mutations Scorecard](https://github.com/quality1441/mutations-scorecard)

---

## Slay the Spire 2 mods

Unofficial fan tools. Not affiliated with or endorsed by Mega Crit.

| | Mod | Notes | Get it |
|:--:|-----|-------|--------|
| <img src="assets/mod-mutations.jpg" alt="" width="32" height="32" /> | **Mutations** | Custom Run modifier: permanent buffs and flaws | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3755226705) · [Nexus](https://www.nexusmods.com/slaythespire2/mods/1318) |
| <img src="assets/mod-infinite-ascent.jpg" alt="" width="32" height="32" /> | **Infinite Ascent** | Climb past Act 3 · **3,000+ unique users** · [public leaderboards](https://quality1441.github.io/infinite-ascent-leaderboard/) | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3775496400) · [Nexus](https://www.nexusmods.com/slaythespire2/mods/1339) |
| <img src="assets/sts2-capsule.jpg" alt="" height="20" /> | **Safeguard Ascent** | Ward-based climb demo on Mutations | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3843944289) |
| <img src="assets/sts2-capsule.jpg" alt="" height="20" /> | **Neow's Workbench** | Debug / balance tools | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3797147271) |
| | **Samples** | Smaller public C# mods | [Hidden Map](https://github.com/quality1441/sts2-hidden-map) · [Potato boulder](https://github.com/quality1441/sts2-rolling-boulder-to-potato) |

---

## Skills

<p>
<img src="https://img.shields.io/badge/C%23-.NET-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell" />
<br/>
<img src="https://img.shields.io/badge/Cloudflare-Workers%20%7C%20D1%20%7C%20DO-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
<img src="https://img.shields.io/badge/Google-OAuth%20%2F%20GIS-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google" />
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira" />
<img src="https://img.shields.io/badge/TestRail-QA-1f6feb?style=flat-square" alt="TestRail" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
<br/>
<img src="https://img.shields.io/badge/OBS-WebSocket-302E31?style=flat-square&logo=obsstudio&logoColor=white" alt="OBS" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/ffmpeg-media-007808?style=flat-square" alt="ffmpeg" />
<img src="https://img.shields.io/badge/Steam%20Workshop-171a21?style=flat-square&logo=steam&logoColor=white" alt="Steam" />
</p>

| Area | Evidence in my work |
|------|---------------------|
| **QA** | Human-gated TestRail writes, operator dashboards, install/test seats |
| **Full-stack** | C# mods + .NET servers, TS/JS web, Python media/OBS |
| **Auth** | Google Identity Services, JWKS verify on Workers, YouTube OAuth |
| **Edge** | Workers, D1, Durable Objects, OG share cards |
| **Delivery** | Pages, Vercel, Workshop/Nexus, Windows installers |
| **AI** | Coding agents for speed; Whisper/local models only when they serve the product |

---

## Google auth across products

| Product | Pattern |
|---------|---------|
| **Challenge Wheel** | Sign in with Google, then your settings sync through a Worker |
| **60scc / Cutline** | Google sign-in for the app; separate Google/YouTube login to upload |
| **Poolland** | Optional Google on [the live game](https://poolland.qaulity1441.workers.dev/); you can still play without an account |
| **Infinite Ascent** | Operator dashboard only for allowlisted Google accounts |

API keys and client secrets stay on the server (or on your PC for local tools). Browser pages do not embed them. Sign-in is optional for play and casual use; it is required only when sync, upload, or admin access needs it.

---

## How I work & AI

<table>
<tr>
<td width="50%" valign="top">

### Builder habits
- Ship something runnable
- Local-first when files/tokens matter
- Docs and install scripts are product
- Own design → build → real-user test → patch

</td>
<td width="50%" valign="top">

### AI as force multiplier
- Accelerate drafts, refactors, research
- Pair on hard physics/sync/packaging
- Keep the QA bar: verify, don't trust "looks right"
- Agents build the product; they are not the product

</td>
</tr>
</table>

**Also:** OBS-first overlays, combined Twitch/YouTube chat, Discord automation, Windows packaging, and [MGML](https://mygamemylifeproductions.com/) as the studio/distribution side.

---

## Currently building

1. **QA Autopilot** - deepen Jira → Claude → TestRail → Playwright with safer defaults  
2. **Lightweight VTuber tool** - modest-PC avatar streaming  
3. **Poolland** - keep [the live build](https://poolland.qaulity1441.workers.dev/) improving  
4. Creator tooling polish (clipping, captions, stream kits)  
5. STS2 mods + Spire Folio as the game patches  

---

## Contact

Open to **software engineering**, **QA automation**, and **full-stack / tooling** roles.

| | |
|--|--|
| **Site** | [mygamemylifeproductions.com](https://mygamemylifeproductions.com/) |
| **GitHub** | [github.com/quality1441](https://github.com/quality1441) |
| **Discord** | [qaulity.s.gy/github](https://qaulity.s.gy/github) |
| **Play** | [Poolland](https://poolland.qaulity1441.workers.dev/) |
