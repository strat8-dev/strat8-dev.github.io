+++
title = "Small Models on Long-Horizon Tasks"
image = "/images/workbench/small-models-long-horizon.svg"
badges = ["research note", "2026"]
+++

We usually think about model cost per token, and we usually think about tasks per millisecond. Both assumptions fall over together on work that runs for minutes: a multi-step research task where every action reads output, decides, and writes again. This note is our evaluation of small open-weight models on exactly that shape of work — and where the economics actually bend.

We ran the same long-horizon task suites on a frontier model and three open-weight models at a fraction of its size, instrumenting per-step cost, recovery from a failed step, and how often a cheap model's answer needed a human or a bigger model to finish it.

The short version: cost per useful action favours the small models on more of the suite than the benchmarks suggest, and the places where it silently does not are the ones with the most branching, not the most steps.
