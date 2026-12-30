# Follow a job through Claw Machine

The smallest way to explore the data model is to run the Rust library tests from the repository root. These exercise request defaults, serialization, scheduling and status values without starting Redis, Docker or an AI session.

```sh
cargo test --locked -p claw-models --lib
```

## Submission and queueing

The [API routes](crates/claw-api/src/routes/jobs.rs) accept jobs using the [shared types](crates/claw-models/src/lib.rs). In [submit_job](crates/claw-redis/src/jobs.rs), a new job has a UUID and a priority. The default is 5.

Consider two pending jobs at priorities 2 and 7. In the absence of other work, the next claim selects 7. A Redis Lua script checks queues from 9 down to 0, removes the first available job ID and adds it to the running set. Moving the ID is atomic. The subsequent reads and writes to the job record happen separately. Sustained high-priority traffic can delay lower-priority work.

## Execution and recovery

The [worker](crates/claw-worker/src/main.rs) chooses an [execution backend](crates/claw-worker/src/executor.rs). In local mode a subprocess runs with the worker's access. In Docker mode the worker manages containers. Choose the backend explicitly and review credential mounts, working directories, network access and resource limits before accepting jobs. The service is intended for trusted operators.

The queue records completion and results together. For an eligible failed standalone job, the failure path permits up to three retries. Pipeline jobs and errors marked cancelled skip that automatic path. Repeated attempts can repeat external effects, so design work to be safe to retry.

## Pipelines

The [pipeline runner](crates/claw-worker/src/pipeline_runner.rs) reads the run and the current step. It can substitute the previous result into the next prompt. At the final step it records completion and releases a held workspace lock. This keeps a sequence of related jobs on one versioned workspace.

## Verification boundaries

The model tests check data contracts. The [Redis integration suite](crates/claw-redis/tests/integration.rs) covers priority, retry, cancellation and results. The suite clears its test database. Only run it against a dedicated disposable Redis instance, with no real data. A model test pass says nothing about service credentials, container isolation or a live pipeline.

See [installation](INSTALL.md), the [architecture index](Documents/architecture/INDEX.md) and the [main README](README.md) for additional context.
