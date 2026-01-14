<div align="center">

# M4DI~UciH4 SMC Institutional Core v3.1

**The most complete Smart Money Concept indicator for MetaTrader 5**  
Institutional-grade analysis with full SMC ecosystem: Market Structure • Order Blocks • FVGs • Liquidity • Breakers • Mitigation • High-Probability Signals

[![Version](https://img.shields.io/badge/version-3.1-blue.svg?style=for-the-badge&logo=meta)](https://www.mql5.com)
[![Platform](https://img.shields.io/badge/platform-MetaTrader%205-orange?style=for-the-badge&logo=meta)](https://www.metatrader5.com)
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![GitHub](https://img.shields.io/badge/github-RizkyEvory-black?style=for-the-badge&logo=github)](https://github.com/RizkyEvory)

</div>

<p align="center">
  <img src="https://via.placeholder.com/1280x720/0f0f1a/00ff9d?text=M4DI+UciH4+SMC+v3.1+Institutional+Preview" alt="SMC Institutional Chart Preview" width="90%"/>
  <br/><br/>
  <em>Powerful, clean, and institutional — designed for serious SMC traders</em>
</p>

## ✨ Key Features

| Feature                        | Description                                                                 | Visual Style          |
|--------------------------------|-----------------------------------------------------------------------------|-----------------------|
| **Market Structure**           | Real-time BOS, CHoCH, Trend Direction & Strength                           | Bold arrows + labels  |
| **Order Blocks**               | Bullish/Bearish, Fresh vs Tested, Strength & Volume based                   | Gradient rectangles   |
| **Fair Value Gaps**            | 4 classifications: Inducement • Mitigation • Terminal • Standard           | Semi-transparent zones|
| **Liquidity Engineering**      | Swing • Equal Highs/Lows • Internal • Mitigation sweeps                     | Dashed projection lines|
| **Breaker & Mitigation Blocks**| Post-BOS reversal zones & liquidity absorption areas                       | Distinctive borders   |
| **Signal Matrix**              | 3 high-confluence signal types (BOS+OB • LGR • FVG Cont)                   | Large entry arrows    |
| **Dashboard**                  | Live status, active components, MTF alignment, risk metrics, trade status  | Dark modern UI        |
| **Multi Timeframe Context**    | D1 • H4 • H1 • M15 alignment (optional)                                    | Compact summary       |
| **Performance Optimized**      | Smart cleanup, fresh-only mode, max display control                        | Clean chart always    |

## 📸 Screenshots Gallery

<p align="center">
  <img src="https://via.placeholder.com/800x450/111122/00d4ff?text=Full+Chart+with+Dashboard+%26+Signals" alt="Full Chart View" width="48%"/>
  <img src="https://via.placeholder.com/800x450/111122/ff006e?text=Order+Blocks+%26+FVG+Clusters" alt="OB & FVG Clusters" width="48%"/>
</p>

<p align="center">
  <img src="https://via.placeholder.com/800x450/111122/39ff14?text=High+Confluence+Buy+Signal" alt="High Confluence Signal" width="48%"/>
  <img src="https://via.placeholder.com/800x450/111122/f4a261?text=Liquidity+Grab+%26+Mitigation" alt="Liquidity Grab & Mitigation" width="48%"/>
</p>

> **Catatan:** Ganti placeholder di atas dengan screenshot asli Anda (disarankan 1920×1080 atau 4K untuk kualitas terbaik)

## 🚀 Installation

1. **Download** file indicator: `M4DI_UciH4_SMC_Institutional.mq5`
2. Buka MetaTrader 5 → **File** → **Open Data Folder**
3. Masuk ke folder: `MQL5 → Indicators`
4. Paste file `.mq5` ke folder tersebut
5. Restart MT5 atau klik kanan Navigator → **Refresh**
6. Drag & drop ke chart favorit Anda (rekomendasi: H1, H4, D1)

## ⚙️ Recommended Settings (Pro Trader Preset)

```ini
[Core Detection]
Swing Lookback          = 6
OB Body Percent         = 68.0
OB Volume Multiplier    = 1.9
FVG Min Size (× ATR)    = 0.55
ATR Period              = 14

[Display Control]
Show Fresh Only         = true
Max OB Display          = 5
Max FVG Display         = 4
Max Liquidity Display   = 6
Max Bars Back           = 400

[Signal & Risk]
Min Confluence          = 4
Min Risk Reward         = 2.2
Max Spread (pips)       = 3.5

[Visual & Dashboard]
Enable MTF              = true
Dashboard X Position    = 20
Dashboard Y Position    = 40
Dashboard Font Size     = 10
```

## 📊 How to Read Signals

| Signal Type    | Trigger Condition                                      | Typical RR | Strength | Best Context                     |
|----------------|--------------------------------------------------------|------------|----------|----------------------------------|
| **BOS+OB**     | Break of Structure + Untested Order Block              | ★★★★☆     | Highest  | Fresh OB + trend alignment       |
| **LGR**        | Liquidity Grab + Mitigation/Breaker confirmation       | ★★★☆☆     | High     | After aggressive sweep           |
| **FVG_CONT**   | Fair Value Gap in direction of trend + confluence      | ★★★☆☆     | Medium   | Continuation after BOS           |

**Confluence Rating Guide**  
●●●●● **HIGH** (≥5 components) → Green zone, highest conviction  
●●●● **MEDIUM** → Yellow zone, still tradable  
●●● **LOW** → Orange zone, wait better setup

## 🛠️ Future Improvement Ideas (Open for Contribution)

- [ ] Session highlighting (Asian, London, NY killzones)
- [ ] Imbalance / Order Flow footprint
- [ ] Auto Fib retracement from major swings
- [ ] Push/Email/Sound alert on new high-confluence signal
- [ ] Backtest statistics panel
- [ ] ICT Silver Bullet / Judas Swing detection
- [ ] Dark/Light theme toggle for dashboard

Pull requests sangat diterima! 🚀

## 📜 License

**MIT License**  
Copyright © 2024–2026 M4DI~UciH4 (RizkyEvory)

Free to use, modify, and distribute — just keep the original credit.

## 🔗 Connect

<p align="center">
  <a href="https://github.com/RizkyEvory">
    <img src="https://img.shields.io/badge/GitHub-@RizkyEvory-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <span>&nbsp;&nbsp;</span>
  <a href="https://x.com/kikukwariorbros">
    <img src="https://img.shields.io/badge/X-@kikukwariorbros-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<div align="center">
  <br/>
  <strong>Trade like institutions. Think like smart money.</strong><br/>
  <em>M4DI~UciH4 SMC Institutional — Level Up Your Edge</em>
  <br/><br/>
  Happy trading & stay disciplined 🟢
</div>
