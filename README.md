<h1 align="center">Yerassyl Yerlan</h1>

<p align="center">
  <b>3rd-year Computing Engineering student · AI-assisted builder &amp; privacy tooling</b><br>
  Astana, Kazakhstan · L.N. Gumilyov Eurasian National University (VT-34)
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yerassyl-yerlan-528a57433/"><img src="https://img.shields.io/badge/LinkedIn-Yerassyl%20Yerlan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/Erasyloo"><img src="https://img.shields.io/badge/Telegram-@Erasyloo-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

I build working prototypes and verification tools for real hackathons: from architecture and threat models to automated tests and live demos.

---

## Hackathon Results

| Result | Event | Project |
|---|---|---|
| **1st place** (sponsor award, $400 in ZEC) | [Zcash Build Weekend 2026](https://buildz.cash/results/815b1a3c-2cb3-405d-91a9-cb59ad8308a9) · Zingo x ZNS Challenge (Dec 2026) | [**Zingo Sybyr**](https://github.com/mynbaev1989-cell/zingo-sybyr): privacy-first ZNS identity layer inside Zingo PC. Judges' score: 81.20 / 100 (#4 of 21 in challenge, Use of Zcash 4.60/5) |
| **85 pts** (final cutoff: 87) | HackAlem AI (Sep 2026) | Team submission |
| **22nd / 101 teams** | Genesis Hackathon 2026 (Nov 2026) | Team *The Best Vibe Coders* (qualifier) |
| **Qualifier** | BCC-HUB x MNU FinTech Hackathon (Nov 2026) | [**reqcheck**](https://github.com/mynbaev1989-cell/bcc-requirements-agent): solo static AI reviewer for requirements documents |

---

## Selected Work

### Zingo Sybyr · Private ZNS Identity Layer for Zingo PC
*Team project (4 people) · 1st place sponsor award, Zingo x ZNS Challenge*

Zingo PC looked up Zcash Names over clearnet, leaking the user's IP. We routed ZNS JSON-RPC lookups, Zcash.me profile checks, avatars, and private reverse lookups through ZingoLib's Nym mixnet with a fail-closed setup (`clearnetFetch: null`), added in-app `ZNS:claim` registration, and built a local Spoof Shield against look-alike names and addresses.

- **My role:** team lead, architecture, interface contracts, AI-agent workflow & verification, threat model review, and final submission.
- **Links:** [Repository](https://github.com/mynbaev1989-cell/zingo-sybyr) · [ZingoLib fork (`feat/mixnet-post`)](https://github.com/mynbaev1989-cell/zingolib/tree/feat/mixnet-post) · [Official judges' review](https://buildz.cash/results/815b1a3c-2cb3-405d-91a9-cb59ad8308a9)
- **Stack:** TypeScript · Electron · Rust · Nym mixnet · Zcash Testnet

### reqcheck · Static AI Reviewer for Requirements Documents
*Solo project · BCC-HUB x MNU FinTech Hackathon qualifier*

Reviews finished software requirements specs before development starts against ISO/IEC/IEEE 29148:2018 and IEEE Std 830-1998. Every defect is tied to exact source lines, code checks every citation against the source text, and clarifying questions are generated for the author. Exports Markdown, PDF, JSON, interactive HTML, and Jira CSV, with an `--offline` mode that needs no API key.

<p align="center">
  <a href="https://github.com/mynbaev1989-cell/bcc-requirements-agent">
    <img src="https://raw.githubusercontent.com/mynbaev1989-cell/bcc-requirements-agent/main/assets/readme/hero.svg" width="100%" alt="reqcheck finding a contradiction between requirement F-2 and acceptance criteria with line references">
  </a>
</p>

- **Measured result:** 100 of 104 labeled defects found across 7 documents (96% recall, 86% precision by line ±1; 85/104 semantic match vs 53/104 from a single prompt to the same model).
- **Links:** [Repository](https://github.com/mynbaev1989-cell/bcc-requirements-agent) · [Interactive HTML report](https://htmlpreview.github.io/?https://github.com/mynbaev1989-cell/bcc-requirements-agent/blob/main/reports/requirements_report.html)
- **Stack:** Python · LLM evaluation · HTML/PDF reporting · GitHub Actions

---

## How I Work

- Architecture, contracts, and threat models before writing code
- Tests written before implementation for critical logic, plus negative (`must-reject`) checks
- Multi-agent AI workflows (Claude Code, Codex, Antigravity) with independent cross-model review and live verification
- Always happy to join strong hackathon teams and student projects

**Stack:** TypeScript · Python · Rust (reading/forks) · Electron · Git · GitHub Actions
