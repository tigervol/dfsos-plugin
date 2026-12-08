# dfsOS for Claude

dfsOS brings daily fantasy sports research into Claude through the dfsOS MCP server at `https://mcp.dfsos.com/mcp`. The package exposes 36 tools (35 read-only research tools plus gap reporting). Without signing in you can ask for DFS lessons, Playbook articles, published model accuracy, upcoming lobby contests, athlete news and injuries, weather, 7-sport game logs, retained completed DraftKings contest results, perfect lineups, and multi-year contest leaderboards. The free tool `report_unanswered_question` records a research question that had no fitting tool. Linking a dfsOS account on the Pro plan adds athlete projections and comparisons, slate research, contest standings and breakdowns, game simulation summaries, Battle Royale boards, winning-roster construction, and Game Style field analysis; the All-Access plan adds public DFS participant profiles, construction tendencies, Game Style duplicate/player analysis, and read-only Sweat Station live contest snapshots with explicit update timestamps. Projections, slate research, and Game Style analysis cover DraftKings and FanDuel where dfsOS offers them; contest results, history, and Sweat Station snapshots are DraftKings only.

## How to use it

Install the plugin, then ask in plain language. Three free examples:

- Explain why a good DFS decision can still lose.
- What's the latest on Josh Allen's knee?
- Who won last Sunday's DraftKings NFL milly maker contest?

For paid research, Claude asks you to connect your dfsOS account the first time a tool needs it.

## What data it sends

Your questions' arguments and, if you link your account, an OAuth token for your dfsOS account, to mcp.dfsos.com; nothing else. See https://dfsos.com/privacy and https://dfsos.com/terms.

## Source

This repository is generated and published from the dfsOS build pipeline; it is not a working tree. Support: support@dfsos.com.
