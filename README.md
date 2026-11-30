# Sports Dashboard

A Python dashboard for live scores, season records and moneyline odds, built to cover many sports. The NFL comes first, and NBA, MLB, NHL and college football follow on the same data layer.

> **Status:** step 2 of 4. The NFL dashboard is live: scores, standings and moneyline odds, refreshing on its own. More sports come next.

## Features

| | NFL (v1) | Other leagues |
|---|---|---|
| Live scores and game status | Yes | Data layer ready |
| Season records and standings | Yes | Data layer ready |
| Moneyline odds | Yes | Data layer ready |
| Dashboard UI | Yes | Planned (step 3) |

## The dashboard

Built with [Streamlit](https://streamlit.io), in a dark theme that is easy on the eyes.

- **Scoreboard:** a card for every game, live games first. Scores, records, TV network and kickoff time in your time zone. Live games show down, distance, who has the ball and a red-zone flag. Upcoming games show the moneyline, spread, total and the win chance the line implies.
- **Standings:** all eight divisions with record, point differential, home, away and division records and streak, plus a playoff picture with the current seven seeds in each conference.
- **Odds:** every posted line for the week, plus next week's lines as soon as books post them. Win chance is shown with the bookmaker's margin (the vig) removed. With an Odds API key, a panel compares the best price across sportsbooks.
- **Auto-refresh:** every 30 seconds, minute or 5 minutes, or off. Responses are cached so a refresh is quick and polite to ESPN.
- **Any week:** pick any preseason, regular season or playoff week from the sidebar.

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
│   ├── dashboard.py       # the Streamlit app
│   ├── formatting.py      # odds math, sorting and grouping (no Streamlit, easy to test)
│   ├── cli.py             # terminal check that the sources answer
│   └── sources/
│       ├── espn.py        # scores, records, standings, DraftKings odds
│       └── odds_api.py    # optional multi-book moneylines
├── tests/
│   ├── fixtures/          # saved ESPN responses
│   ├── test_espn_parsing.py
│   ├── test_formatting.py
│   └── test_dashboard.py  # renders the whole app against saved data
├── .streamlit/config.toml # theme
├── app.py                 # entry point: streamlit run app.py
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

# Optional: copy the env file to add an Odds API key or change the time zone
cp .env.example .env

# Start the dashboard (opens http://localhost:8501)
streamlit run app.py

# Or check the data sources from the terminal
python -m sports_dashboard.cli
python -m sports_dashboard.cli --league nba

# Run the tests and the linter
pytest
ruff check .
```

## Roadmap

1. ~~Project setup and data sources~~
2. ~~NFL dashboard: scoreboard, standings and odds views~~
3. More sports, caching and a fuller test suite
4. Deploy to AWS with GitHub Actions CI/CD

## License

MIT
