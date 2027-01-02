+++
title = "octo"
image = "/images/workbench/octo.svg"
badges = ["rust", "tokio", "grpc", "kubernetes"]
+++

The service mesh and job scheduler that runs the research fleet: multi-tenant, queue-aware, and built so a failed experiment costs minutes of engineer time, not an afternoon. In production on both stacks we run.

## what it does

- Schedules research jobs across a pool of GPU and CPU workers, queue-aware and fair-share per tenant.
- Runs as the control plane for everything that touches a model: experiments, evals, and the batch pipelines behind our papers.
- Reports back into `pulse`, so a failed run shows up as a number before someone has to go looking for it.

Written in Rust on tokio; the API is gRPC, the state is a plain Postgres we can dump and read.

## links

- [github](https://github.com/strat8-dev)
