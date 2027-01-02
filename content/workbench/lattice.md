+++
title = "lattice"
image = "/images/workbench/lattice.svg"
badges = ["python", "fastapi", "sqlite", "docker"]
+++

A small experiment runner that pins everything a result depends on — code, data, environment — into one re-runnable unit, and turns a folder of runs into a queryable history. Born inside the research team; now the way both organisations publish numbers.

## what it does

- `lattice run` records code, data, environment and config into one sealed unit; `lattice rerun` reproduces it on a clean machine.
- Every run is a row in a queryable history: filter by model, seed or dataset, and diff two runs cell by cell.
- Exports the numbers behind a paper directly into the manuscript's tables.

Python, FastAPI for the small web surface, SQLite for the store — one container, no cluster required.

## links

- [github](https://github.com/strat8-dev)
