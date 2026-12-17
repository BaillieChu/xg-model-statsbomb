# How much do body part and play pattern improve a location-based xG model?

IS507 Final Project · Mengling Chu & IChen (Alisha) Lin

**Research question:** How much do body part and play pattern improve a location-based expected-goals (xG) model, and are its probabilities trustworthy?

- 📄 Final report: [`IS507_Final_Report.pdf`](IS507_Final_Report.pdf)
- 📊 Final slides: [`IS507_Final_Slides.pdf`](IS507_Final_Slides.pdf)
- 📝 Data and modelling decisions: [`data_log.md`](data_log.md)
- Midterm version of the repository: git tag `midterm`

## Summary

Expected goals (xG) is the probability that a shot becomes a goal. We fit logistic regressions on 37,488 non-penalty shots from four complete 2015/16 leagues (Premier League, La Liga, Serie A, Ligue 1) in StatsBomb Open Data, adding one feature group at a time: location, then body part, then play pattern. Models are compared on held-out matches by log loss and calibration, and the final model is evaluated once on a sealed test set. Pre-match Bet365 odds from football-data.co.uk are used to check whether the probabilities are equally reliable for favourites and underdogs.

**Findings**

- **Body part adds the most.** Validation log loss falls from 0.2725 (location only) to 0.2636 with body part (−3.3%) and to 0.2606 with play pattern (−1.1%). The final model, Model 3, closes 41% (validation) and 35% (test) of the gap between the location-only model and StatsBomb's own xG.
- **The midterm biases are fixed on unseen data.** The location-only model over-predicted headers and shots after corners and under-predicted counter-attacks; Model 3 removes these biases on both validation and test.
- **The probabilities can be trusted for favourites but not fully for underdogs.** Model 3 is well calibrated for shots by the favourite, but over-predicts shots by the underdog by about 36 goals (z = −2.7) on both validation and test. Body part and play pattern do not explain this gap.

**Recommendation:** add body part and play pattern to location-based xG models and use the results to compare players and teams of similar strength, but do not use xG alone to compare a favourite with an underdog. The next step is to add defender and goalkeeper positions (StatsBomb freeze frames).

## Key numbers

| | |
|---|---|
| Matches | 1,517 (4 leagues; Ligue 1 has 377 of 380 in the source) |
| Raw events | 5,321,459 |
| Shots / non-penalty shots | 37,888 / 37,488 |
| Non-penalty goals | 3,569 (9.5%) |
| Split by match (train / validation / test) | 1,061 / 227 / 229 matches → 26,115 / 5,739 / 5,634 shots |
| Goal rate (train / validation / test) | 9.8% / 9.4% / 8.6% |

**Log loss** (lower is better)

| Model | Features | Validation | Test |
|---|---|---|---|
| Baseline 0 | none (training goal rate) | 0.3108 | 0.2934 |
| Baseline 1 | distance, angle | 0.2725 | 0.2571 |
| Model 2 | + body part | 0.2636 | not evaluated |
| **Model 3 (final)** | + play pattern | **0.2606** | **0.2486** |
| StatsBomb xG | benchmark only | 0.2433 | 0.2327 |

Only the final model was evaluated on test; the baselines are shown as reference points. Test values are lower for every model because the test goal rate is lower, so compare models within a column.

**Model 3 odds ratios** (compared with a foot shot from regular play at the same spot)

| Feature | Odds ratio |
|---|---|
| Header | 0.30 |
| Counter-attack | 1.65 |
| Corner | 0.53 |
| Distance (per yard) | 0.905 |
| Free kick / throw-in / other pattern | 1.02 / 0.89 / 1.05 |

**Error analysis** (actual minus expected goals, z in brackets)

| Group | Validation: Baseline 1 | Validation: Model 3 | Test: Baseline 1 | Test: Model 3 |
|---|---|---|---|---|
| Headers | −93 (−7.8) | −7 (−0.8) | −86 (−7.1) | +4 (+0.5) |
| Corners | −57 (−5.7) | −3 (−0.3) | −56 (−5.4) | +4 (+0.5) |
| Counter-attacks | +25 (+5.8) | +8 (+1.5) | +11 (+2.5) | −9 (−1.5) |

**Calibration by team strength, Model 3** (actual vs expected goals)

| Group | Validation | Test |
|---|---|---|
| Favourites | 354 vs 356 (z −0.1) | 294 vs 308 (z −0.9) |
| Underdogs | 183 vs 219 (z −2.7) | 189 vs 226 (z −2.7) |

## Repository structure

```
.
├── README.md
├── IS507_Final_Report.pdf           # final report (main text ≤ 5 pages)
├── IS507_Final_Slides.pdf           # final presentation slides
├── data_log.md                      # every data and modelling decision, with evidence
│
├── download_leagues.py              # 1. download StatsBomb events, build the shot table
├── download_odds.py                 # 2. download football-data.co.uk odds files
├── odd.py                           # 3. join odds to matches, convert to win probabilities
├── check_bundesliga.py              # 4a. why the Bundesliga has only 34 matches
├── find_missing_matches.py          # 4b. which 3 Ligue 1 matches are missing
├── data_profile.py                  # 5. size, columns and types of every dataset
├── eda.py                           # 6. exploratory analysis and figures
├── baseline.py                      # 7. split by match, Baselines 0 and 1, predictions file
├── models.py                        # 8. Models 2 and 3, validation comparison, error analysis
├── calibration_by_strength.py       # 9. calibration for favourites vs underdogs
├── statsbomb_benchmark.py           # 10. StatsBomb xG on validation
├── test_eval.py                     # 11. final model on the test set (run once)
├── show_shot.py                     # (optional) one raw shot JSON vs one row of the shot table
│
├── outputs/                         # terminal output of each script
├── docs/
│   └── data_profile.md              # data profile written by data_profile.py
├── figures/                         # charts used in the report and slides
│   ├── model_calibration.png        #   Figure 1: Baseline 1, Model 3, StatsBomb (validation)
│   └── calib_by_strength_p_m3.png   #   Figure 2: favourites vs underdogs (validation)
└── data/
    ├── team_name_map.csv            # football-data name → StatsBomb name (45 teams)
    ├── processed/                   # shot tables, split.csv, match_odds.csv,
    │                                #   predictions.csv (train + validation),
    │                                #   test_predictions.csv, model_results.csv, test_results.csv
    └── raw/                         # not in the repo (large); recreated by steps 1–2
```

## How to reproduce

**Requirements:** Python 3.10+ and the packages below. The raw event files are saved with pandas, so use the **same numpy major version** to save and to read them (we use numpy < 2).

```bash
pip install "numpy<2" pandas pyarrow matplotlib scikit-learn statsbombpy requests
```

**Run the scripts in order from the project folder** (each one reads files written by the step before):

```bash
python download_leagues.py        > outputs/download_output.txt 2>&1
python download_odds.py           > outputs/download_odds_output.txt 2>&1
python odd.py
python check_bundesliga.py
python find_missing_matches.py
python data_profile.py            > outputs/profile_output.txt 2>&1
python eda.py pl laliga ligue1 seriea > outputs/eda_output_4leagues.txt 2>&1
python baseline.py                > outputs/baseline_output.txt 2>&1
python models.py                  > outputs/models_output.txt 2>&1
python calibration_by_strength.py p_b1 > outputs/calibration_by_strength_p_b1_output.txt 2>&1
python calibration_by_strength.py p_m3 > outputs/calibration_by_strength_p_m3_output.txt 2>&1
python statsbomb_benchmark.py     > outputs/statsbomb_benchmark_output.txt 2>&1
python test_eval.py               > outputs/test_output.txt 2>&1
```

Steps 1–2 need an internet connection and take a while (about 1,500 match files). If `data/processed/` is already present, you can start from `data_profile.py`.

**Notes**

- The split sorts match IDs before shuffling with seed 507, so it is the same on every machine. The midterm numbers differ slightly because the midterm split did not sort first (data_log M6).
- `test_eval.py` evaluates the final model on the test set. The final model was chosen on validation before this script was run (data_log M7, M10).

## Data sources

- **StatsBomb Open Data**: https://github.com/statsbomb/open-data (event data, 2015/16), downloaded with [statsbombpy](https://github.com/statsbomb/statsbombpy). Data provided by StatsBomb under their open-data terms.
- **football-data.co.uk**: https://www.football-data.co.uk/ (match results and pre-match Bet365 odds, 2015/16).

## Team

Mengling Chu · IChen (Alisha) Lin
