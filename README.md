<div align="center">

<h1>Nicolas Bohn</h1>

**Quantitative Trader & Security Researcher**

Mid-frequency trading on Hyperliquid · Market microstructure · AI/ML research<br>
Advocate for decentralized, self-custodial and private systems

[![Hyperliquid](https://img.shields.io/badge/Venue-Hyperliquid-0F1A1F?style=for-the-badge&labelColor=50E3C2)](https://hyperliquid.xyz)
[![Proton](https://img.shields.io/badge/Proton-Security_Contributor-6D4AFF?style=for-the-badge&logo=proton&logoColor=white)](https://proton.me/blog/protonmail-security-contributors)
[![PGP](https://img.shields.io/badge/PGP-Contact-1f2328?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)](#contact)
[![Bitcoin](https://img.shields.io/badge/Bitcoin-Self--Custody-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](#principles)

</div>

---

## Hyperliquid Research

Real-time market data, microstructure analysis and AI/ML research agents, combined into one pipeline for **Hyperliquid perpetuals**, core and **HIP-3** markets.

Markets are not equally efficient everywhere, all the time. The work is about finding where they are not, and proving it before acting on it.

Open-source building block: **[hl-recorder](https://github.com/NicolasBohn/hl-recorder)** — a robust real-time recorder for Hyperliquid market data (order book, trades, BBO, asset context) to Parquet, core and HIP-3 markets.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" alt="Research pipeline: market data, microstructure and AI/ML agents, signal fusion, validation, forward paper trading, execution" width="420">
</picture>
</div>

<details>
<summary><b>Research Areas & Capabilities</b></summary>

### Market Microstructure
- Level 2 order book, BBO and trade-print analysis
- Order flow, liquidity depth and price impact
- Queue position, fill modeling and latency

### Derivatives & On-Chain Intelligence
- Open interest, funding rates and perpetual basis
- Liquidations and cascade dynamics
- Oracle and mark price behavior
- Wallet fills and large trader behavior

### Cross-Market Intelligence
- Cross-exchange price discovery and lead-lag relationships
- HIP-3 equity-linked perpetual markets
- Equity reference data and macroeconomic indicators

### AI & Machine Learning
- Multi-agent research workflows: hypothesis, implementation, independent review
- Predictive modeling, regime detection and signal fusion
- Pre-registered hypotheses, out-of-sample and placebo testing
- Transaction cost modeling and execution-aware optimization

### Historical Research Data
- ~228 GB Hyperliquid L2 order book history (~354 days)
- ~43 GB proprietary Hyperliquid raw market data
- ~26 GB wallet fill history (~90 days)
- ~7 GB HIP-3 market data
- ~330 GB total historical market data, including external sources

**Execution Venue:** Hyperliquid exclusively

</details>

---

## Research Philosophy

**The objective is not to predict every market movement — it is to identify statistically defensible, economically executable edge.**

- **Evidence over intuition:** Hypotheses are fixed before the data is read and must survive out-of-sample testing.
- **Net edge over accuracy:** Predictive performance matters only after fees, spread, slippage and funding.
- **Mechanics over indicators:** Focus on liquidity, order flow and how prices are formed.
- **Forward over backtest:** Real-time paper trading is the final judge before capital.
- **Automation with verification:** AI agents accelerate research; statistics decide what is real.

---

<a id="principles"></a>
## Principles

> [!IMPORTANT]
> **Don't trust, verify.**
> I build for and support decentralized, permissionless and private systems —
> Bitcoin, self-custody, self-hosted infrastructure and end-to-end encryption.

These principles shape the tools I rely on:

- **Self-custody** — private keys remain on dedicated hardware, never with a custodian. *OneKey*
- **Private communication** — federated, end-to-end encrypted messaging without a central gatekeeper. *Element (Matrix), Signal*
- **Local-first data** — knowledge and research stay on my own devices, encrypted and synchronized peer-to-peer. *Anytype*
- **Self-hosted infrastructure** — automation runs on local hardware rather than third-party clouds. *Home Assistant*
- **Local AI** — open-weight models run on my own GPU; prompts, data and research never leave the machine. *Ollama, llama.cpp*
- **Tracking resistance** — trackers, fingerprinting and ad networks are blocked by default. *Brave*

---

## Open Source

Contributions to open-source tooling, mostly in Rust:

- **[craft-anything](https://github.com/storytold/craft-anything)** — software analysis toolkit. 9 merged pull requests: source-map parsing, code-signature checks, asset extraction, startup configuration.
- **[craft-libs](https://github.com/storytold/craft-libs)** — shared Rust libraries. DXF binary export fix (merged), MP3 duration fix (in review).
- **[gridcraft](https://github.com/storytold/gridcraft)** — Rust spreadsheet engine. Depreciation function fix (in review).
- **[hass-govee_light_ble](https://github.com/harwoodspike/hass-govee_light_ble)** — Home Assistant integration for Govee Bluetooth lights. D-Bus connection leak fix (in review).
- **[hl-recorder](https://github.com/NicolasBohn/hl-recorder)** — real-time Hyperliquid market-data recorder: reconnects, gap logging, hourly Parquet rotation.
- **[VAMOStrategy](https://github.com/NicolasBohn/VAMOStrategy)** — Pine Script v6 strategy: volatility-adjusted momentum with ATR-based risk management.

---

## Security Research

- Listed in the [Proton Security Contributors](https://proton.me/blog/protonmail-security-contributors) (*Nicolas Bohn*, 2026)
- Coordinated disclosure to Proton's bug bounty program: 6 reports across SimpleLogin, Proton Bridge, Proton VPN and Proton Drive, with multiple rewarded findings including one rated high severity (CVSS 8.1)
- Focus areas: authentication and session management, timing side channels, local credential storage, client-side cryptography
- Details are published only after a fix and with the vendor's approval

---

## Contact

- **Email:** [dev@nicolasbohn.de](mailto:dev@nicolasbohn.de) — PGP encrypted mail preferred
- **PGP key:** [`publickey.asc`](publickey.asc) · ed25519
- **Fingerprint:** `25CF 95F6 6498 685F 98C8  5F67 06DB D21C 8580 5E1D`

For security disclosures, please encrypt with the key above.

---

## Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![Pine Script](https://img.shields.io/badge/Pine_Script-131722?style=flat-square&logo=tradingview&logoColor=white)

**Research & Modeling**<br>
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Market Data & Execution**<br>
![Hyperliquid API](https://img.shields.io/badge/Hyperliquid_API-50E3C2?style=flat-square) ![WebSockets](https://img.shields.io/badge/WebSockets-4A4A55?style=flat-square) ![Apache Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)

**AI Systems**<br>
![Multi-Agent Systems](https://img.shields.io/badge/Multi--Agent_Systems-8B5CF6?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![llama.cpp](https://img.shields.io/badge/llama.cpp-1f2328?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

**Infrastructure**<br>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)

---
