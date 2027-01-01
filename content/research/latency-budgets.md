+++
title = "Latency Budgets for Agentic Pipelines"
badges = ["whitepaper", "2026"]
+++

When a single request fans out into dozens of model calls, retries, and tool executions, end-to-end latency stops being a number and starts being a distribution with a tail that keeps growing as the system gets busier. This whitepaper is the method we use to keep that tail honest: how to split a budget across a fan-out, where to put the clocks, and how to read what they come back with.

A latency budget is a per-request contract: the work a request fans out into may spend a stated amount of time in total, and each branch gets a share sized by its expected cost, not by how much it wants. The reference implementation attaches a budget to the request at the edge, charges each branch against it as work happens, and degrades — rather than times out — when a branch is overdrawn.

The rest of the paper is the accounting: why naive p95 breaks under fan-out, which failure modes to instrument for, and the dashboards that make the numbers legible to someone who was not there when the budget was set.
