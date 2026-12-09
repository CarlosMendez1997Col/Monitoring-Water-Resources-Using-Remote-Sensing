# Jal Rekha — Indian Water Efficiency Tracker

**An interactive ledger of India’s water-efficiency progress (1990–2023).**

Jal Rekha places official Indian figures and global datasets side-by-side so you can see what is being measured, where the numbers agree, and where they diverge. The gaps are treated for further improvement.

> **Note:** This is an independent educational project. It is not an official product of the Ministry of Jal Shakti or any government body.

## Live Demo

** https://indian-water-efficiency-tracker.vercel.app/ ** 


## What you can explore

| Section | What it shows |
|---------|---------------|
| **Efficiency** | FAO Water Use Efficiency (total & agricultural) trends |
| **Compare** | Side-by-side ministry vs global numbers with explanations of differences |
| **Groundwater** | Groundwater trends and related indicators |
| **Access** | Rural tap connections (Jal Jeevan Mission) and related access metrics |
| **Climate / Resources** | Per-capita water, withdrawals, irrigation, and related charts |
| **Sources** | Transparent list of data sources used |

### Key features
- Year inspector (1990–2023) — jump to any year or scrub the timeline
- KPI cards showing long-term change (e.g. FAO WUE, rural tap coverage, per-capita water)
- Discrepancy table that classifies differences (real divergence, definition mismatch, directionally aligned, etc.)
- Interactive charts for WUE, sectors, groundwater, access, and irrigation
- Clean, dark-mode interface designed for clarity

## Data sources (1990–2023)

Compiled from public sources including:
- FAO (AQUASTAT / SDG 6.4.1)
- World Bank
- WHO/UNICEF Joint Monitoring Programme (JMP)
- India
- Central Water Commission (CWC)
- Central Ground Water Board (CGWB)
- Ministry of Jal Shakti / PIB publications
- Jal Jeevan Mission data

All figures are presented with their original source context. No interpolation is used where official series are sparse.

## Tech stack

- React 19 + TypeScript
- TanStack Router / Start
- Tailwind CSS
- Recharts
- Vite

## Local development

```bash
git clone https://github.com/aditeep30-debug/Indian_Water_Efficiency_Tracker.git
cd Indian_Water_Efficiency_Tracker
npm install
npm run dev Moving all files into a single folder
