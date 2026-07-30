# Feasibility & Life-Cycle Cost Assessment of Alternative Drive Systems (BEMU vs. HEMU) for Regional Rail Transit (RB95)

> **Academic Project** | Westsächsische Hochschule Zwickau (WHZ) – Faculty of Automotive Engineering  
> **Authors**: Abdur Rafay, Muhammad Hamza Khan, Krushang Desai  
> **Route**: RB95 (Zwickau Hbf – Aue – Johanngeorgenstadt) | Erzgebirgsbahn (55.4 km)

---

## 📌 Project Overview

This study evaluates the technical feasibility, operational viability, and economic performance of replacing diesel passenger trains with **Battery Electric Multiple Units (BEMU)** and **Hydrogen Electric Multiple Units (HEMU)** on the non-electrified regional rail line **RB95** in Saxony, Germany.

Given the mountainous topography, steep gradients (up to ~28‰), and lack of overhead track electrification on the Erzgebirgsbahn line, full line electrification is economically unviable. This project delivers a data-driven model analyzing route dynamics, operational schedules, energy management, and Life-Cycle Costs (LCC) to determine the optimal zero-emission propulsion strategy.

---

## 🔑 Key Achievements & Findings

- **Economic Superiority of BEMUs**: Identified **BEMU** as the most cost-effective solution over a 24-hour operational model, achieving total project costs of **€19.78M** vs. **€21.58M** for HEMUs (**€1.8M savings / ~8.3% cost reduction**).
- **Lower Capital & Maintenance Expenditure**: 
  - Vehicle fleet procurement (3 trainsets): BEMU (€18.30M) vs. HEMU (€20.10M).
  - Trackside vehicle maintenance: BEMU (€0.0084/km) vs. HEMU (€0.0089/km).
- **Operational Energy Balance**: Modeled segment-wise traction energy demands, proving that a **600 kWh battery capacity** combined with fast-charging infrastructure at line terminals (Zwickau Hbf & Johanngeorgenstadt) fully supports uninterrupted 6-roundtrip daily operations per train without timetable disruptions.
- **Environmental Impact**: Validated local zero-emission operations, significantly reducing carbon footprint and ambient noise pollution along sensitive nature reserves in the Ore Mountains (Erzgebirge).

---

## 📊 Technical & Operational Comparison

| Parameter | BEMU (Battery Electric) | HEMU (Hydrogen Electric) |
| :--- | :--- | :--- |
| **Specific Energy Consumption** | 3.9 kWh/km | 5.9 kWh/km |
| **Onboard Energy Capacity** | 600 kWh (Li-Ion Battery) | 600 kWh (Fuel Cell + Buffer Battery) |
| **Fleet Requirement** | 3 Trainsets | 3 Trainsets |
| **Terminal Dwell / Charge Time** | 9 – 11 min (at 600 kW station) | 9 – 17 min (Refueling / Buffer Charge) |
| **Total Life-Cycle Cost (3 Trains)** | **€19,780,272.77** | **€21,580,294.57** |
| **Vehicle Fleet Cost** | €18,300,000 (€6.1M / train) | €20,100,000 (€6.7M / train) |
| **Main Advantage** | Lower Capex/Opex, simple infrastructure | High operational range per single charge |

---

## 🛤️ Line & Operational Profile (RB95)

- **Total Route Distance**: 55.4 km
- **Number of Scheduled Stops**: 19 stations
- **Key Hubs / Timing Anchors**: Zwickau (Sachs) Hbf, Wilkau-Haßlau, Aue (Sachs), Schwarzenberg (Erzgeb), Johanngeorgenstadt.
- **Topography**: Steep gradients requiring regenerative braking power recuperation into onboard storage systems during mountain descents.
- **Daily Operating Program**: 20 hours/day operating window | 6 round-trips per train | 12 one-way trips per train.

---

## 🛠️ Assessment Methodology

1. **Infrastructure Analysis**: Evaluated track profiles, curve radii, station dwell times, and axle-load limits ($18\text{ t}$ limit).
2. **Energy Consumption Modeling**: Segment-wise calculations tracking acceleration, gradient resistances, regenerative braking efficiency, and auxiliary electrical loads.
3. **Charging Infrastructure Design**: Feasibility of overhead island charging vs. stationary fast-charging terminals ($600\text{ kW}$) integrated into regular dwell times.
4. **Life-Cycle Cost (LCC) Estimation**: Comprehensive modeling covering fleet acquisition, energy/hydrogen tariffs, infrastructure maintenance, train crew labor, and battery/fuel cell degradation overheads.

---

## 📁 Repository Structure

```text
├── docs/
│   ├── Comparison_of_BEMU_and_HEMU_Report.pdf  # Final Comprehensive Technical & Cost Report
│   └── Presentation_Slides.pdf                 # Project Defense & Summary Slides
└── README.md                                   # Project Overview & Summary
