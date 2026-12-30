<div align="center">

<h1>Nicolas Bohn</h1>

**Quantitative Trader & Security Researcher**

Mid-frequency trading on decentralized perpetual exchanges · Market microstructure · AI/ML research<br>
Advocate for decentralized, self-custodial and private systems

[![DEX Perpetuals](https://img.shields.io/badge/Venues-DEX_Perpetuals-0F1A1F?style=for-the-badge&labelColor=50E3C2)](#dex-research)
[![Proton](https://img.shields.io/badge/Proton-Security_Contributor-6D4AFF?style=for-the-badge&logo=proton&logoColor=white)](https://proton.me/blog/protonmail-security-contributors)
[![PGP](https://img.shields.io/badge/PGP-Contact-1f2328?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)](#contact)
[![Bitcoin](https://img.shields.io/badge/Bitcoin-Self--Custody-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](#principles)

</div>

<a id="dex-research"></a>
## DEX Research

Real-time market data, microstructure analysis and AI/ML research agents, combined into one pipeline for **perpetuals on decentralized exchanges**. Hyperliquid (core and **HIP-3**) is the most deeply covered venue; Lighter, Aster, edgeX and Extended are part of the cross-venue research.

Markets are not equally efficient everywhere, all the time. The work is about finding where they are not, and proving it before acting on it.

Open-source building block: **[hl-recorder](https://github.com/NicolasBohn/hl-recorder)** — a robust real-time recorder for Hyperliquid market data (order book, trades, BBO, asset context) to Parquet, core and HIP-3 markets.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" alt="Research pipeline: market data, microstructure and AI/ML agents, signal fusion, validation, forward paper trading, execution" width="420">
</picture>
</div>

**Data:** 300+ GB compressed (Parquet and gzip) · 375 days of L2 order books · 430+ days of wallet fills · self-recorded real-time streams since August 2026

## Security Research

- Listed in the [Proton Security Contributors](https://proton.me/blog/protonmail-security-contributors) (*Nicolas Bohn*, 2026)
- Coordinated disclosure to Proton's bug bounty program: 6 reports across SimpleLogin, Proton Bridge, Proton VPN and Proton Drive, with multiple rewarded findings including one rated high severity (CVSS 8.1)
- Focus areas: authentication and session management, timing side channels, local credential storage, client-side cryptography
- Details are published only after a fix and with the vendor's approval

## Open Source

- **Craft projects (Rust)** — 10 merged pull requests across [craft-anything](https://github.com/storytold/craft-anything) and [craft-libs](https://github.com/storytold/craft-libs): source-map parsing, code-signature checks, asset extraction, DXF export. Fixes for craft-libs and [gridcraft](https://github.com/storytold/gridcraft) in review.
- **[hass-govee_light_ble](https://github.com/harwoodspike/hass-govee_light_ble)** — Home Assistant integration for Govee Bluetooth lights. D-Bus connection leak fix (in review).
- **[VAMOStrategy](https://github.com/NicolasBohn/VAMOStrategy)** — Pine Script v6 strategy: volatility-adjusted momentum with ATR-based risk management.

## Research Philosophy

- **Evidence over intuition:** Hypotheses are fixed before the data is read and must survive out-of-sample testing.
- **Net edge over accuracy:** Predictive performance matters only after fees, spread, slippage and funding.
- **Forward over backtest:** Real-time paper trading is the final judge before capital.

<a id="principles"></a>
## Principles

**Don't trust, verify.**

- **Self-custody** — long-term holdings are secured by keys on dedicated hardware, never with a custodian. *OneKey*
- **Private communication** — end-to-end encrypted messaging without a central gatekeeper where possible. *Element (Matrix), Signal*
- **Local-first and self-hosted** — knowledge stays on my own devices, and automation runs on local hardware. *Anytype, Home Assistant*

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Apache Parquet](https://img.shields.io/badge/Apache_Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## Contact

- **Email:** [dev@nicolasbohn.de](mailto:dev@nicolasbohn.de) — PGP encrypted mail preferred
- **PGP key:** [`publickey.asc`](publickey.asc) · ed25519
- **Fingerprint:** `25CF 95F6 6498 685F 98C8  5F67 06DB D21C 8580 5E1D`

For security disclosures, please encrypt with the key above.
