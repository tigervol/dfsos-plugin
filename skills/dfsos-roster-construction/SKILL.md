---
name: dfsos-roster-construction
description: Describe how winning, top-1%, cashing or all retained DraftKings lineups were built for a sport and slate type with dfsOS, and check which historical aggregates exist. Use for salary-left, position, stack and ownership tendencies, not for projections, lineup building or participant profiles.
---

Use `get_roster_construction` (a linked dfsOS account on the Pro or All-Access plan) and
`describe_data_coverage` (free) for pooled construction of retained completed
DraftKings contests. Use discovered tool schemas; a loaded skill does not
prove its tools are connected. If a needed tool is absent, use supported tool
discovery when available. If it remains unavailable, explain that this
conversation lacks the dfsOS tool connection; do not claim a lookup ran,
invent evidence, ask for credentials, or fall back to browser automation,
Computer Use, shell commands or direct private API calls for dfsOS retrieval.
Explain permission, rate-limit or service errors honestly without upgrade
suggestions.

For “What's a safe amount of salary to leave on a Sunday NFL main slate?”,
call `get_roster_construction` with `sport: nfl`, `slate_type: main`, a
window of at most 1100 inclusive days ending no later than today, and the
cohorts that answer the question (`first_place`, then `cashed` or `field` for
contrast). Report the p10/p50/p90 of `construction.salary_left` as retained
tendencies with `sample.contests` and `sample.lineups`; the percentiles are
n-weighted means of per-contest percentiles. For “What's the most common
winning position to use in FLEX for NFL main slates?”, add `position: FLEX`
and `cohort: first_place` and report `construction.position_usage.FLEX`
counts and shares. Use `contest_size` when the user names a field size.
Quote `slate_type_method`; main-slate classification is a documented
heuristic, not a DraftKings label. Partial standings are reported in
`coverage.completeness_min`.

Before a question about years, sports or contest families that may be
outside retained data, call `describe_data_coverage` and answer from
`coverage_by_sport` rather than from an empty result. Quarantined and
non-final contests are excluded everywhere; say so when coverage matters.

## Game Style field and duplicate analysis

For field-level strategy breakdowns across DraftKings or FanDuel contests, call
`get_game_style_field` (linked Pro or All-Access account) with `sport`, optional
`platform` (`draftkings` or `fanduel`), `years`, `game_style` (`Classic` or
`Showdown`) and `sections` (`summary`, `stacks`, `salary`, `ownership`, `captain`,
`scores`, `multi_entry`). For deep duplicate-lineup and dup-risk analysis, call
`get_game_style_duplicates` (linked All-Access plan) with `include` (`duplicates`,
`roster`). Both are read-only, omit ROI metrics, and honor paused field-analysis
states cleanly.

These tools return no lineups, projections, recommendations, profit or ROI,
and this skill does not build lineups, enter contests or evaluate pick'em.
