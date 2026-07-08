# Premier League Match Prediction Model

A quantitative football prediction model built in Python that identifies 
positive expected value (EV) betting opportunities in the Premier League 
using a multi-factor Poisson distribution framework.

## What the Model Does

- Predicts Home Win, Draw, and Away Win probabilities for any Premier 
  League fixture
- Compares model probabilities against real bookmaker odds to identify 
  market mispricings
- Outputs ranked betting recommendations with confidence ratings and 
  EV calculations
- Filters out implausible recommendations where model-market discrepancy 
  exceeds 20%

## Methodology

The model combines several analytical components:

**Data Pipeline** — Four seasons of Premier League match data (2022/23 
to 2025/26) sourced from football-data.co.uk, including real bookmaker 
odds and shots on target data used as a proxy for Expected Goals (xG).

**Rating System** — Regularised attack and defence ratings per team 
derived from proxy xG, incorporating exponential decay weighting 
(recent matches weighted more heavily) and season-level importance 
weights.

**Prediction Engine** — Poisson distribution model generating full 
scoreline probability matrices, converted to match outcome probabilities 
with realistic expected goals constraints.

**Adjustment Factors** — Team-specific home advantage multipliers, 
league position weighting derived from current season standings, and 
head-to-head correction factors based on xG history.

**Validation** — Walk-forward out-of-sample validation across two full 
test periods (2024/25 and 2025/26), tested against real bookmaker 
average odds. Combined OOS ROI: -6.2%, with the draw market showing 
consistent positive edge at +10.6% OOS ROI.

## Key Findings

| Bet Type | OOS Bets | Win Rate | OOS ROI | Confidence |
|---|---|---|---|---|
| Draw | 167 | 25.1% | +10.6% | HIGH |
| Away Win | 349 | 29.8% | -5.0% | MODERATE |
| Home Win | 268 | 35.4% | -18.2% | LOW |

The draw market shows consistent positive out-of-sample edge across 
both test periods. Home win bets systematically underperform, likely 
due to limitations of the proxy xG home advantage calibration.

## Notebook Structure

| Cell | Purpose |
|---|---|
| 1 | All imports |
| 2 | Multi-season data loader — 4 seasons, real odds, shots data |
| 3 | Core probability functions — Poisson engine |
| 4 | Proxy xG calibration from shots on target |
| 5 | Full model rebuild — ratings, standings, position weights |
| 6 | Team-specific home advantage and prediction function |
| 7 | Walk-forward out-of-sample validation |
| 8 | Forward-looking fixture analyser — weekly gameweek tool |
| 9 | Promoted team initialisation for new season |

## How to Use

1. Open the notebook in Google Colab
2. Run **Runtime → Run all**
3. In Cell 8, update `upcoming_fixtures` with real odds from 
   Oddschecker or OddsPortal
4. Run Cell 8 only to generate recommendations
5. Focus on HIGH confidence draw bets — the only market with 
   consistent positive OOS edge

## Data Sources

- Match results and bookmaker odds: [football-data.co.uk](https://www.football-data.co.uk)
- Proxy xG derived from shots on target data
- Calibrated to known Premier League xG average of 1.15 per team 
  per match (Opta published data)

## Limitations and Future Work

- Proxy xG from shots on target is a simplification of true xG
- Home advantage calibration produces extreme values for some teams 
  due to proxy xG variance
- In-sample ROI significantly overstates real-world performance — 
  OOS validation is the honest benchmark
- Future improvements: real xG data from Opta or StatsBomb, closing 
  line drift analysis, team-specific tactical adjustment factors

## Skills Demonstrated

Python, pandas, NumPy, statistical modelling, Poisson distribution, 
data pipeline construction, walk-forward validation, financial modelling, 
expected value framework, investment thesis development

## Author

Chemistry student at the University of Edinburgh transitioning into 
finance and quantitative analysis. Built as a portfolio project 
demonstrating applied quantitative skills relevant to investment 
analysis and private equity.
