# 🏏 Match X-Ray - IPL Edition

An interactive **Power BI Analytics Dashboard** & **Data Engine** for in-depth analysis of Indian Premier League (IPL) cricket matches and ball-by-ball delivery analytics.

---

## 📌 Overview

**Match X-Ray** provides actionable insights and detailed visual analytics for IPL cricket history. From macro-level tournament statistics down to micro-level ball-by-ball metrics, this dashboard breaks down match dynamics, player performances, match phases (Powerplay, Middle Overs, Death Overs), boundary tracking, and toss impact.

---

## 📁 Repository Structure

```
├── Match X-Ray - IPL Edition.pbix   # Power BI Dashboard File
├── DimMatches.csv                   # Dimension Table: Match Metadata (Season, Teams, Venue, Toss, Winner, POTM)
├── FactDeliveries.csv               # Fact Table: Ball-by-ball Deliveries (Runs, Extras, Wickets, Phase, Batter/Bowler)
├── .gitattributes                   # Git LFS configurations for large data files
└── README.md                        # Documentation
```

---

## 📊 Data Architecture

The solution uses a **Star Schema** dimensional model:

- **`DimMatches` (Match Dimension)**:
  - Match details, dates, seasons, venues, participating teams.
  - Match outcomes: winner, win margins (runs/wickets), Player of the Match.
  - Toss dynamics: toss winner, toss decision.

- **`FactDeliveries` (Delivery Fact Table)**:
  - Granular ball-by-ball events (over, delivery, batter, non-striker, bowler).
  - Scoring metrics: runs off bat, extras (wides, no-balls, byes, leg-byes, penalty).
  - Wicket events: dismissal type, player dismissed, fielders involved.
  - Derived attributes: game phase (Powerplay, Middle, Death), boundary markers, dot ball indicators.

---

## 🚀 Getting Started

1. **Prerequisites**:
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
   - Install [Git LFS](https://git-lfs.github.com/) to handle large dataset files.

2. **Clone the Repository**:
   ```bash
   git clone <YOUR-REPOSITORY-URL>
   cd "MATCH X-RAY"
   ```

3. **Open the Dashboard**:
   - Double-click `Match X-Ray - IPL Edition.pbix` to launch the Power BI interactive report.
   - If prompted, update data source file paths pointing to `DimMatches.csv` and `FactDeliveries.csv`.

---

## 💡 Key Features & Metrics

- 🎯 **Match Summary & X-Ray View**: Instant breakdown of match progression and key turning points.
- ⚡ **Phase-by-Phase Breakdown**: Performance comparison across Powerplay, Middle, and Death overs.
- 🏏 **Batter & Bowler Deep Dives**: Strike rates, economy rates, dot ball percentages, and boundary percentages.
- 🎲 **Toss & Venue Insights**: Visualizing toss decision advantages and venue scoring patterns.

---

## 🛠️ Built With

- **Power BI Desktop** - Data Visualization & DAX Modeling
- **Data Engine** - Dimensional Modeling (Star Schema)
- **Git LFS** - Large File System tracking for heavy datasets
