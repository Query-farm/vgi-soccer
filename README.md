<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-soccer</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-soccer/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-soccer/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-soccer/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-soccer?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/soccer/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-soccer</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

World football (soccer) in SQL: league tables for the Premier League, La Liga, the
Bundesliga, Serie A, Ligue 1 and about 215 other competitions; live scores and full-season
fixtures; box scores, line-ups, match events and play-by-play with expected goals (xG);
squads, leaderboards and player season lines, plus every men's World Cup since 1930. Data is
fetched on demand, cached briefly in memory, and never stored or rehosted. No credentials
are needed.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/soccer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'soccer' AS soccer (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-soccer@v0.3.1 vgi-soccer'
);

-- Leicester City won the 2015-16 Premier League with 81 points.
SELECT team_name, points
FROM soccer.main.standings(league := 'eng.1', season := 2015)
WHERE rank = 1;

-- Argentina won the 2022 World Cup final on penalties.
SELECT winner, team1_penalties, team2_penalties
FROM soccer.main.world_cup_matches(2022)
WHERE round = 'Final';

-- The league directory resolves eng.1 to the Premier League.
SELECT league_name FROM soccer.main.leagues WHERE league_slug = 'eng.1';
```

## Documentation

- **[Orchard: vgi-soccer](https://query.farm/products/orchard/connectors/soccer/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/soccer/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
