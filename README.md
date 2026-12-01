<p align="center">
  <img src="banner.png" alt="artaprem-boop — Security Researcher" width="100%" />
</p>

<p align="center"><em>No scanner-only claims. No inflated severity. Every finding proven with a runnable PoC.</em></p>

Security researcher and bug bounty hunter. I audit code at pinned commits and prove every finding with a runnable proof-of-concept before reporting it.

## Bug Bounty Highlights

| Program | Finding | Severity |
| --- | --- | --- |
| **Fractal Bitcoin** | 35 verified findings submitted across 7 audit rounds and a High hunt (node, ord fork, BRC-20 indexer, InSwap, stake-indexer), including 1 High: case-inverted `removeLiq` drains the swap pool | High · Medium · Low |
| **Safe** | `SafeWebAuthnSignerSingleton` as Safe owner lets anyone drain the Safe with no keys | High |
| **Allegro** (Intigriti) | Per-user purchase quantity limit not enforced server-side | Medium (CVSS 5.3) |
| **DataDome** (YesWeHack) | Captcha page renders any caller-supplied URL in a full-screen iframe | Medium (CVSS 5.9) |
| **Paraloom** | `BridgeState.total_withdrawn` never updated — withdrawal accounting reads 0 forever | Low |

## Currently

- Hunting bugs on Fractal Bitcoin and Intigriti programs
- Building a standalone, generic Dogecoin web wallet
- Competing in prediction and build bounties on make.fun as `@techid`
- University student — OOP (C++) and Big Data analysis coursework

## What I Hunt

- **Smart contracts** — access control, accounting desync, underflows, missing auth (Solidity, Rust, Go)
- **Web & API security** — auth bypass, IDOR, business-logic flaws, SSRF
- **Bitcoin ecosystem** — BRC-20, ord, indexers, DLCs, merged mining
- **Method** — read the code at a pinned commit, reproduce it with a PoC, report it to the project's own template. One report = one bug. Stop once proof is sufficient.

## Ask Me About

Smart-contract auditing · Web & API security · Bitcoin ecosystem · BRC-20 · DLCs · Bug bounty methodology

## Building

- **bug-bounty-methodology** — my hunting method: pinned-commit audits, runnable PoCs, honest severity: [github.com/artaprem-boop/bug-bounty-methodology](https://github.com/artaprem-boop/bug-bounty-methodology)
- **Doge Wallet** — a standalone, generic Dogecoin web wallet: [doge-wallet-chi.vercel.app](https://doge-wallet-chi.vercel.app)
- **make.fun** — competing in prediction and build bounties as `@techid`

## Tech & Tools

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Bitcoin-F7931A?style=flat-square&logo=bitcoin&logoColor=white" alt="Bitcoin" />
  <img src="https://img.shields.io/badge/Dogecoin-C2A633?style=flat-square&logo=dogecoin&logoColor=white" alt="Dogecoin" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

## About

- University student, Indonesia
- Focus: Bitcoin & Dogecoin, BRC-20, DLCs, smart-contract and web security

## Contact

- X: [@basedcrrypto](https://x.com/basedcrrypto)
- Intigriti: researcher `bsdanym`
- YesWeHack: hunter `BasedAnym`
