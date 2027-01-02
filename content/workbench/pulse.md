+++
title = "pulse"
image = "/images/workbench/pulse.svg"
badges = ["typescript", "react", "clickhouse", "websocket"]
+++

Dashboards and alerting for the fleet: traces, latency budgets and burn rates in one view, with a query layer that speaks the same language as the rest of the stack. Open-sourced when the design stabilises.

## what it does

- One view per service: latency budget, error budget and burn rate, with the trace that broke it one click away.
- Budgets are declared per route — the same budgets the research notes argue about — and the dashboard shows the spend.
- Alerting on the numbers that matter to a run: queue depth, worker health, cost per job.

TypeScript and React on the front, Clickhouse behind it, websockets for the live trace feed.

## links

- [github](https://github.com/strat8-dev)
