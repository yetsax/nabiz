# Nabız

**Public live data on one globe, linked in one graph.**

![Nabız: the world's pulse, live](assets/cover.jpg)

Nabız ("pulse" in Turkish) collects public data such as earthquakes, disaster alerts, ship traffic, internet outages and news. It shows them on a 3D globe and connects them as objects, so you can move from an event to a country, a shipping route or a news story.

> This repository is the project page. The source code is private, and the tool is for personal use.

## What it does

- **Every data point has a source and an age.** If a source is down or a quota is used up, the dashboard says so instead of showing old data as new.
- **Cross-checking.** Earthquake reports from USGS, EMSC and GeoNet are matched by time and place. Single-source news is marked.
- **Link graph.** The screenshot shows 3,308 objects and 5,972 links built from live data.
- **Summaries with evidence.** Each sentence points to a numbered source. Without an AI provider, a rule-based summary uses the same evidence.
- **Replay.** Look back over the last 24 hours or 7 days.

![Globe and link graph side by side](assets/split-view.jpg)

## How it is built

- Python backend that runs on the standard library alone, JavaScript front end
- Read-only MCP server, so an AI assistant can query the graph
- More than 90 automated tests that run offline
- Listens on the local machine only

## Boundaries

Nabız uses public sources and does not profile people. The question-and-answer agent has so far been tested with simulated model responses only.

Data: USGS, EMSC, GeoNet, GDACS, NASA EONET, NOAA SWPC, IODA, CISA, World Bank, Wikidata and others, each under its own terms.
