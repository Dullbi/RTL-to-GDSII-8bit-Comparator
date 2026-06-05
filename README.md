<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=8-bit%20Comparator%20%E2%80%94%20RTL%20to%20GDSII&fontColor=ffffff&fontSize=30&animation=fadeIn&fontAlignY=42" alt="header"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1000&color=58A6FF&center=true&vCenter=true&width=640&lines=From+behavioral+Verilog+to+custom+silicon.;180nm+%E2%86%92+90nm+%E2%86%92+45nm+%E2%80%A2+timing+closed." alt="typing"/></a>

![Verilog](https://img.shields.io/badge/Verilog-AA0000?style=for-the-badge&logo=v&logoColor=white)
![Cadence Genus](https://img.shields.io/badge/Cadence%20Genus-008375?style=for-the-badge&logoColor=white)
![Cadence Innovus](https://img.shields.io/badge/Cadence%20Innovus-007A7A?style=for-the-badge&logoColor=white)

</div>

## 🔩 Overview

A custom **8-bit gate-level comparator** in Verilog HDL (`==`, `>`, `<`), optimized for datapath logic and Boolean minimization, taken through the **complete RTL-to-GDSII flow** across multiple technology nodes.

## 🌊 The Flow

```
RTL (Verilog) → Genus synthesis (MMMC) → Innovus floorplan
   → placement → CTS → routing → SPEF extraction → STA → GDSII
```

## 🌟 Highlights

- 🧮 Designed for `==`, `>`, `<` with **leakage-aware sizing**.
- 🏭 Full closure across **180nm, 90nm and 45nm** — multi-node scaling & physical-aware design.
- ⏱️ Synthesized with **Cadence Genus (MMMC)**, floorplanned in **Innovus**; placement, CTS, routing all optimized.
- 📐 Post-layout **parasitic extraction (SPEF)** and **static timing analysis** meeting setup & hold margins.

## 🛠️ Tech Stack

`Verilog` · `Cadence Genus` · `Cadence Innovus` · `Virtuoso` · `STA` · `SPEF`

<div align="center">
<br/>
<a href="https://github.com/Dullbi"><img src="https://img.shields.io/badge/⬅_Back_to_Profile-58A6FF?style=for-the-badge&logoColor=white"/></a>
</div>
