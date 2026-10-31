
<div align="center">

### Quantitative Trader & Researcher — Algorithmic Trading & Market Microstructure

Building AI-driven quantitative research and algorithmic trading systems<br>
Market microstructure · Multi-factor alpha research · Mid-frequency trading<br>
Security researcher · Advocate for decentralized, self-custodial and private systems

[![NexQuant](https://img.shields.io/badge/Project-NexQuant-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TPTBusiness/NexQuant)
[![Proton](https://img.shields.io/badge/Proton-Security_Contributor-6D4AFF?style=for-the-badge&logo=proton&logoColor=white)](https://proton.me/blog/protonmail-security-contributors)
[![Bitcoin](https://img.shields.io/badge/Bitcoin-Self--Custody-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](#principles)

</div>

---

## 🧬 NexQuant — Quantitative Research & Algorithmic Trading

AI-driven, multi-agent research infrastructure focused on discovering, validating and executing systematic trading strategies on **Hyperliquid**.

Combining **market microstructure analysis, multi-factor alpha modeling, cross-exchange intelligence and machine learning** to investigate predictive signals across mid-frequency trading horizons.

### Research Architecture

```mermaid
flowchart TD
    A[Multi-Source Market Data] --> B[Data Engineering & Feature Extraction]
    B --> C[Market Microstructure & Order Flow]
    B --> D[Derivatives & Wallet Intelligence]
    B --> E[Cross-Exchange & Macro Signals]

    C --> F[Multi-Factor Alpha Modeling]
    D --> F
    E --> F

    F --> G[AI Research Agents & ML Models]
    G --> H[Signal Generation & Regime Detection]
    H --> I[Walk-Forward & OOS Validation]
    I --> J{Statistical & Economic Validation}

    J -- Fail --> G
    J -- Pass --> K[Cost-Aware Strategy Selection]
    K --> L[Hyperliquid Execution & Risk Management]
```

> [!NOTE]
> **Predictability ≠ Profitability.**
> Research focuses on statistically robust, out-of-sample signals that remain economically viable after fees, spread, slippage, funding and execution costs.

<details>
<summary><b>Research Areas & Capabilities</b></summary>

### Market Microstructure
- Level 2 order book analysis, liquidity depth and spread dynamics
- Order flow imbalance, trade aggressor analysis and price impact
- Market liquidity, volatility regimes and microstructure signals

### Derivatives & On-Chain Intelligence
- Open interest, funding rates and perpetual futures basis
- Liquidation events, liquidation proximity and cascade dynamics
- Wallet fills, position tracking and large trader behavior
- Smart money analysis, wallet consensus and HLP activity
- TWAP execution patterns and large trade detection

### Cross-Market Intelligence
- Cross-exchange price discovery and lead-lag relationships
- Binance, Bybit, OKX and Deribit market intelligence
- Options, equity reference data and macroeconomic indicators
- Hyperliquid HIP-3 equity-linked perpetual markets

### Quantitative Research & Machine Learning
- Multi-factor alpha research and predictive modeling
- LLM-driven autonomous research agents
- Time-series foundation models (e.g. Kronos)
- Feature engineering, regime detection and signal fusion
- Statistical validation, walk-forward testing and backtest analysis
- Transaction cost modeling and execution-aware optimization
- Mathematical invariants and property-based testing

### Historical Research Data
- ~228 GB Hyperliquid L2 order book history (~354 days)
- ~43 GB proprietary Hyperliquid raw market data
- ~26 GB wallet fill history (~90 days)
- ~7 GB HIP-3 market data
- ~330 GB total historical market data, including external sources

**Execution Venue:** Hyperliquid exclusively  
**Research Infrastructure:** Redis · PostgreSQL/TimescaleDB · QLib · llama.cpp

</details>

---

## 🎯 Research Philosophy

**The objective is not to predict every market movement — it is to identify statistically defensible, economically executable alpha.**

- **Evidence over intuition:** Research hypotheses must survive rigorous out-of-sample testing.
- **Net alpha over accuracy:** Predictive performance matters only when it translates into executable returns after costs.
- **Microstructure over indicators:** Focus on market mechanics, liquidity, order flow and price formation.
- **Multi-source intelligence:** Combine independent information sources and measure their incremental predictive value.
- **Robustness over complexity:** Prefer reproducible, validated models over overfitted strategies.
- **Automation with verification:** AI agents accelerate research; mathematical and statistical tests determine validity.

---

<a id="principles"></a>
## ₿ Principles

> [!IMPORTANT]
> **Don't trust, verify.**
> I build for and support decentralized, permissionless and private systems —
> Bitcoin, self-custody, self-hosted infrastructure and end-to-end encryption.

---

## 🔍 Security Research

| | |
|---|---|
| 🏆 | Listed in the [Proton Security Contributors](https://proton.me/blog/protonmail-security-contributors) (*Nicolas Bohn*, 2026) |
| 🌐 | Bug bounty research on on-chain & exchange infrastructure — API, authentication and protocol integrity |

---

## 🛠️ Stack

| Quant & AI | Data & Infrastructure | Exploring |
|---|---|---|
| <kbd>Python</kbd> <kbd>QLib</kbd> <kbd>llama.cpp</kbd> <kbd>Multi-Agent Systems</kbd> | <kbd>PostgreSQL</kbd> <kbd>TimescaleDB</kbd> <kbd>Redis</kbd> <kbd>Docker</kbd> <kbd>Linux</kbd> | <kbd>Rust</kbd> |

---
