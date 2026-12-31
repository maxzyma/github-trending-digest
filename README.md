# GitHub Trending Digest

Read the [daily reports](daily/), [weekly reports](weekly/), or [monthly reports](monthly/) to see which projects attracted attention and what evidence supports their use. Compare a daily analysis with the list for the same date to distinguish a change in rank from a change in adoption.

## Find a report

| File | What it contains |
|---|---|
| `daily/YYYY-MM-DD.raw.json` | The captured GitHub Trending snapshot, when available |
| `daily/YYYY-MM-DD.md` | The ranked list for that date |
| `daily/YYYY-MM-DD-analysis.md` | Project analysis, evidence and risk tags |
| `weekly/YYYY-WNN.md` | Recurring projects and changes across the week |
| `monthly/YYYY-MM.md` | Trends across the month |

The [report index](index.md) groups summaries by period. Its links use published paths without the Markdown extension. To read a report in this repository, open the corresponding directory above and select the file ending in `.md`. Some historical entries have only a summary. A missing snapshot cannot be reconstructed by fetching today's ranking.

## How to assess the evidence

Star growth measures attention. For a new project, compare that growth with the issue history, pull requests, contributor concentration and signs of use. The reports also draw on Hacker News, X, Reddit and specialist communities when discussions are available. Risk tags flag issues such as licensing, dependency, cost, privacy and maintenance.

## Archive and reuse

The [capture workflow](.github/workflows/capture-trending.yml) saves raw snapshots. To reproduce a report collection, select a Git revision and read the index and Markdown files at that same revision. Preserve the front matter when copying reports. The [metadata generator](previews/gen-frontmatter.py) extracts titles, counts and risk tags from the text.

This repository publishes the archive without building a GitHub Pages site. [latest.json](latest.json) contains a Liquid template for the latest-report feed. Consumers reading the repository directly should use the dated files for data. [CLAUDE.md](CLAUDE.md) documents the editorial conventions and index format.
