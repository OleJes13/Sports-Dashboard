# Sports Dashboard

A Python dashboard for live scores, season records and moneyline odds, built to cover many sports. The NFL comes first, and NBA, MLB, NHL and college football follow on the same data layer.

> **Status:** step 1 of 4. The project layout and data layer are in place and tested against live data. The dashboard UI comes next.

## Features

| | NFL (v1) | Other leagues |
|---|---|---|
| Live scores and game status | Yes | Data layer ready |
| Season records and standings | Yes | Data layer ready |
| Moneyline odds | Yes | Data layer ready |
| Dashboard UI | Planned (step 2) | Planned (step 3) |

## Data sources

Every source is free.

| Source | Provides | Key needed |
|---|---|---|
| [ESPN public site API](https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard) | Scores, game status, team records, standings, broadcast, venue, and DraftKings moneyline, spread and total for upcoming games | No |
| [The Odds API](https://the-odds-api.com) (optional) | Moneylines from many US sportsbooks, for side-by-side comparison | Yes, free tier: 500 requests a month |

ESPN's endpoints are public but unofficial, so the parsers treat every field as optional and the tests run against saved responses in `tests/fixtures/`.

## Project layout

```
Sports-Dashboard/
├── src/sports_dashboard/
│   ├── config.py          # settings and the supported leagues
│   ├── models.py          # Game, TeamLine, Odds, Standing (shared by every sport)
│   ├── cli.py             # terminal check that the sources answer
│   └── sources/
│       ├── espn.py        # scores, records, standings, DraftKings odds
│       └── odds_api.py    # optional multi-book moneylines
├── tests/
│   ├── fixtures/          # saved ESPN responses
│   └── test_espn_parsing.py
├── .env.example
└── pyproject.toml
```

## Getting started

Requires Python 3.11 or newer.

```bash
git clone https://github.com/<your-username>/Sports-Dashboard.git
cd Sports-Dashboard
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

# Optional: copy the env file and add an Odds API key
cp .env.example .env

# Check the data sources from the terminal
python -m sports_dashboard.cli
python -m sports_dashboard.cli --league nba

# Run the tests and the linter
pytest
ruff check .
```

## Roadmap

1. ~~Project setup and data sources~~
2. NFL dashboard: scoreboard, standings and odds views
3. More sports, caching and a fuller test suite
4. Deploy to AWS with GitHub Actions CI/CD

## License

MIT
