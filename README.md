# IPL Data Analysis Dashboard (2008–2023)

An interactive Power BI dashboard analyzing 16 seasons of Indian Premier League (IPL) cricket data — covering player performance, captaincy records, venues, and toss trends across 1,032 matches.

![Dashboard Preview](IPL_page-1_Impactful_Players.png)

## 📊 Project Overview

This project explores IPL match data from 2008 to 2023 to answer questions like:
- Who are the most impactful bowlers and batsmen, home and away?
- Which captain has led the most matches?
- Which stadiums have hosted the most games?
- Who holds the record for most Player of the Match awards?
- Does winning the toss actually help a team win the match?

## 🗂️ Dataset

- **Source file:** `Girls_Team_Data.xlsx` (single sheet: `Cricket_data`)
- **Size:** 1,032 rows × 39 columns
- **Coverage:** IPL seasons 2008–2023
- **Key fields:** teams, toss decision, innings scores, overs/runs/wickets, key batsmen/bowlers per side, captains, player of the match, venue, umpires, and match results

## 📄 Dashboard Pages

| Page | Description |
|------|-------------|
| **1. Impactful Players** | Top bowlers and batsmen by wickets/boundaries, home vs. away |
| **2. Captain & Most Influential Players** | Most-capped player in IPL history (MS Dhoni) and top captains by home/away appearances |
| **3. Stadiums** | Stadiums that have hosted the most IPL matches |
| **4. Most MVP** | Players with the most Player of the Match awards |
| **5. Toss Impact** | Toss decision trends by team and season |
| **6. Conclusion** | Key quantified takeaways from the analysis |

## 🔑 Key Findings

- **MS Dhoni** is the most-capped player in IPL history, leading both home and away captaincy appearances by a wide margin.
- **AB de Villiers** holds the record for most Player of the Match awards (25), ahead of Chris Gayle.
- **Wankhede Stadium, Mumbai** has hosted the most IPL matches of any venue.
- Teams have historically preferred to **bowl first** after winning the toss (651 matches) over batting first (373 matches).
- The gap between "bowl first" and "bat first" decisions was widest in **2022**.

## 🛠️ Tools Used

- **Power BI** — dashboard design, DAX measures, and visualizations
- **Excel / Python (pandas, openpyxl)** — data cleaning and preliminary exploration

## 📌 Notes & Limitations

- The `home_key_bowler` / `home_key_batsman` fields store **pairs of players** rather than individuals, so some player-level rankings reflect specific partnerships rather than pure individual totals.
- The toss-analysis page currently shows toss *decision* trends (bat/bowl first by team and season) rather than a direct **toss-win vs. match-win conversion rate** — a natural next step would be adding that metric to more precisely answer "does winning the toss increase your chances of winning?"
- A couple of totals (e.g., stadium match counts) are being reconciled between the visuals and the summary conclusions.

## 🚀 Future Improvements

- Add a toss-win → match-win conversion rate metric
- Split multi-player fields (key batsman/bowler pairs) into individual player rows for cleaner rankings
- Extend analysis to include team-vs-team head-to-head records

## 📷 Screenshots

See the `/images` folder (or attached PNGs) for full-resolution views of each dashboard page.

---

*Built as a personal data analysis project using publicly available IPL match data.*
