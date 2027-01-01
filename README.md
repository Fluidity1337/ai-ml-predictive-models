# Sports Predictive Models

A Python pipeline that estimates how likely a run is in the first inning of each day's MLB games. Bettors call these markets NRFI (no run first inning) and YRFI (yes run first inning).

Each run:

1. Fetches the day's schedule, probable pitchers and lineups from the MLB Stats API.
2. Adds pitcher and team stats from Statcast and FanGraphs, using `pybaseball`.
3. Scores each game from 0 to 100 with a weighted model. **A higher score means a first-inning run is more likely.**
4. Adds first-inning results where they are available.
5. Calibrates the scores to probabilities with logistic regression (scikit-learn).
6. Builds an HTML sheet of the games, and can post it to Discord.

The repository also holds early, unfinished work on tennis and NBA.

## The scoring model

Weights and ranges live in [`config/features/mlb_rfi_features.json`](config/features/mlb_rfi_features.json). Each stat is clamped to its range, scaled to 0–1 and multiplied by its weight.

| Feature | What it measures | Weight |
| --- | --- | --- |
| `xFIP` | Pitcher's expected fielding-independent ERA | 0.353 |
| `BarrelPct` | Share of batted balls hit hard at an ideal angle | 0.176 |
| `f1_era` | Pitcher's first-inning ERA | 0.118 |
| `WHIP` | Walks and hits allowed per inning | 0.118 |
| `wRCp1st` | Team's first-inning run creation (wRC+) | 0.118 |
| `wOBA3` | Weighted on-base average of the first three hitters | 0.118 |

## Setup

You need Python 3.9 to 3.11.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -e ".[tests]"
cp .env.example .env               # optional: add a Discord webhook
```

## Usage

Run commands from the project root.

```bash
# Full pipeline for one date (defaults to today)
python -m src.pipelines.run_mlb_rfi_pipeline 2025-07-22
```

On Windows, `run_daily_pipeline.ps1` runs the pipeline and `setup_scheduled_task.ps1` schedules it daily. Both contain a hardcoded project path to change first.

To run one step at a time, see the [script reference](docs/scripts.md).

## Project layout

| Path | Contents |
| --- | --- |
| `src/pipelines/` | Daily pipeline entry point |
| `src/utils/mlb/` | Data fetching, feature lookups and scoring |
| `src/models/sports/` | Calibration, plus sport-specific code |
| `src/renderers/` | HTML sheet builder |
| `config/` | Paths, API endpoints, logging and model weights |
| `data/` | Raw, interim and processed game data |
| `docs/` | Feature definitions, architecture and workflow notes |
| `tests/` | Tests and a backtest script |

## Known limits

- The feature weights were set by hand, not learned from data.
- There is no out-of-sample accuracy result yet, so treat the output as experimental.
- The daily run fits its calibration on that day's games only. Calibration should be fitted on past games.
- Despite its name, the `calibrated_p_nrfi` field holds the probability of a run, not of no run. The calibration step returns one minus the no-run probability.
- The FanGraphs client tests fail because the `mlb_fangraphs_api_url` setting is missing from `config/config.yaml`.
