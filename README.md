<p align="center">
  <img src="docs/img/banner.png" alt="davis-sdr-greenhouse Version 1.0" width="100%">
</p>

<p align="center">
  <b>⏮️ Previous version (1.0) · current system: <a href="https://github.com/Sibajx/davis-sdr-greenhouse-v2">davis-sdr-greenhouse-v2</a></b><br><br>
  <b>Experimental validation and SDR telemetry decoding for Davis Vantage Pro 2 stations in greenhouse drying systems.</b><br>
  The software and data behind the article published in <i>IJSAMI</i> Vol. 20, 2026.
</p>

<p align="center">
  <a href="https://github.com/Sibajx/davis-sdr-greenhouse/actions"><img alt="CI/CD Pipeline" src="https://github.com/Sibajx/davis-sdr-greenhouse/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square"></a>
  <a href="CITATION.cff"><img alt="Version" src="https://img.shields.io/badge/version-1.0-64748b?style=flat-square"></a>
  <a href="paper/"><img alt="Publication Status" src="https://img.shields.io/badge/paper-published_in_IJSAMI_Vol._20,_2026-1d4ed8?style=flat-square"></a>
  <a href="https://github.com/Sibajx/davis-sdr-greenhouse-v2"><img alt="Current version" src="https://img.shields.io/badge/➡️_current_version-Version_2-0e7490?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="PDR" src="https://img.shields.io/badge/packet_delivery-95.10%25-22c55e?style=for-the-badge">
  <img alt="Availability" src="https://img.shields.io/badge/availability-99.98%25-22c55e?style=for-the-badge">
  <img alt="Temperature MAE" src="https://img.shields.io/badge/temperature_MAE-0.156_°C-2dd4bf?style=for-the-badge">
  <img alt="Humidity MAE" src="https://img.shields.io/badge/humidity_MAE-0.352_%25-2dd4bf?style=for-the-badge">
</p>

---

> [!WARNING]
> ### ⏮️ This is the previous version (1.0)
> It is kept **unchanged** only as the reference for the published article. It is no longer developed or operated.
> **For the current system, go to [➡️ Sibajx/davis-sdr-greenhouse-v2](https://github.com/Sibajx/davis-sdr-greenhouse-v2)** (Version 2, the main repository): corrected protocol decoding, a two-phase SDR watchdog (MTBF from 1.5 h to 60 h), a web dashboard and a second validation campaign (November 2026).

| | Version 1.0 (this repo) | **Version 2** |
|---|---|---|
| Status | 📦 Frozen: article reference | ✅ **In continuous operation** |
| Packet delivery (same method) | 98.93 % (95.10 % with the article's method) | **99.09 %** |
| Watchdog restarts | 15.8 / day | **0.4 / day** |
| Interface | curses console | **Web dashboard** with history, reception monitor and exports |
| Repository | [davis-sdr-greenhouse](https://github.com/Sibajx/davis-sdr-greenhouse) | **[davis-sdr-greenhouse-v2](https://github.com/Sibajx/davis-sdr-greenhouse-v2)** |

---

## 📄 Manuscript & Publication
* **Status:** Published in *IJSAMI Vol. 20, 2026*
* **Full Manuscript PDF:** Available in [`paper/`](paper/)
* **Reproducibility Guide:** See [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md)

---

## ⚙️ Architecture

```mermaid
flowchart LR
  ISS["🌦️ Davis Vantage Pro 2<br/>902–928 MHz FHSS"] -. radio .-> SDR["📻 RTL-SDR"]
  subgraph EDGE["🍓 Edge computer (ARM / Linux)"]
    SDR --> RTL["rtldavis -tf US"]
    RTL --> CRC{"CRC-16<br/>valid?"}
    CRC -- yes --> DEC["Decoder<br/>wind · temp · RH · rain · solar · UV"]
    CRC -- no --> X["discard"]
    DEC --> CSV[("CSV black box")]
    DEC --> DB[("SQLite WAL<br/>every 60 s")]
    DEC --> TUI["🖥️ curses panel"]
    WD["🐕 watchdog 30 s"] -. restarts .-> RTL
  end
```

Layer-by-layer description: [`docs/architecture.md`](docs/architecture.md) · Figure 1 of the paper.

---

## 📊 Experimental Results — Version 1.0 (Aug 29 – Sep 4, 2026)

| Metric / Parameter | Evaluation Value |
| :

<table>
<tr>
<td width="50%"><img src="figures/png/Figure_3_Temperature_MultiDay.png" alt="Temperature, SDR vs official station"><br><sub>Figure 3 · Temperature</sub></td>
<td width="50%"><img src="figures/png/Figure_4_Humidity_MultiDay.png" alt="Relative humidity, SDR vs official station"><br><sub>Figure 4 · Relative humidity</sub></td>
</tr>
<tr>
<td width="50%"><img src="figures/png/Figure_6_Solar_MultiDay.png" alt="Solar radiation"><br><sub>Figure 6 · Solar radiation</sub></td>
<td width="50%"><img src="figures/png/Figure_7_UV_MultiDay.png" alt="UV index"><br><sub>Figure 7 · UV index</sub></td>
</tr>
</table>

<details>
<summary><b>📈 Agreement and reliability figures</b></summary>
<p align="center">
  <img src="figures/png/Figure_2_Bland_Altman.png" alt="Bland-Altman agreement" width="49%">
  <img src="figures/png/Figure_9_Reliability_Timeline.png" alt="Reliability timeline" width="49%">
</p>
</details>

<sub>PNG previews of the published figures; the vector PDFs are in <a href="figures/"><code>figures/</code></a>.</sub>

---

## 🛠️ Hardware Requirements

| | Part |
|---|---|
| 🍓 | **Single Board Computer:** Raspberry Pi 5 |
| 📻 | **SDR Receiver:** Nooelec NESDR SMArt v5 (RTL2832U / R820T2) |
| 🌦️ | **Weather Station:** Davis Vantage Pro2 (915 MHz ISM Band) |

---

## 🚀 Quick Start & Reproducibility
```bash
# Clone repository
git clone https://github.com/Sibajx/davis-sdr-greenhouse.git
cd davis-sdr-greenhouse

# Install dependencies
pip install -r requirements.txt

# Run unit tests & CRC validation
pytest tests/
```

For full details on dataset processing and figure reproduction, refer to [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md).

---

## 🌱 Related

| Repository | What it is |
|---|---|
| **[davis-sdr-greenhouse-v2](https://github.com/Sibajx/davis-sdr-greenhouse-v2)** | Version 2 in continuous operation: web dashboard, MTBF from 1.5 h to 60 h |
| **[solarsys](https://github.com/Sibajx/solarsys)** | Monitoring and control of the solar fruit dryers that use this weather data |

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
