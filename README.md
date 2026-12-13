# Aluízio Lira

**Senior Backend Engineer · Distributed Systems · Python & AWS**

I build and operate **data-intensive systems**. My work focuses on keeping queues moving, recovering interrupted jobs, and controlling cloud costs as traffic grows.

[Engineering case studies](https://aluiziolira.dev) · [LinkedIn](https://www.linkedin.com/in/aluiziolira) · [hi@aluiziolira.dev](mailto:hi@aluiziolira.dev)

## Production work

- **Scaling search workers.** I replaced fixed batches with a continuous worker pool and scaled capacity by backlog per running task. Median queue age fell from **about 132 minutes to 3**. Caching configuration and combining writes cut SQL statements per job **from 11 to 3**.
- **Upgrading Aurora PostgreSQL.** I diagnosed storage bloat, checked driver compatibility across **33 repositories**, and helped coordinate the migration from PostgreSQL 15 to 18. Moving to a fresh cluster on the same compute tier reduced storage volume by **about 60%** and monthly production RDS spend by **25%**.
- **Moving long-running workers to ECS Fargate.** On a platform handling **120M+ daily requests** across SQS, SNS, and proxy traffic, I proposed the move from Lambda, migrated one worker, and validated the phased rollout. Both runtimes consumed the same queues, so we could roll back with one configuration change.
- **Making failures searchable.** I built a pipeline for **millions of error events a day**. Kinesis ingested the events and Glue wrote partitioned Parquet files to S3, so engineers could investigate failures with SQL in Athena.

## Independent projects

- [**Async-Patterns Performance Lab**](https://github.com/aluiziolira/async-patterns) benchmarks synchronous and asynchronous HTTP clients. In the lab workload, throughput rose from **130 to 2,500 requests per second**. The code implements bounded concurrency, retry budgets, and circuit breakers.
- [**Rate Limit Patterns**](https://github.com/aluiziolira/rate-limit-patterns) implements three rate limiting algorithms. Redis runs each check and update atomically with Lua. Contract tests check that the Redis and in-memory implementations make the same decisions.
- [**SQL Throughput Challenge**](https://github.com/aluiziolira/sql-throughput-challenge) compares five PostgreSQL read strategies on one million rows. Multiprocessing reached **124,378 rows per second**. Streaming with an async cursor used **97% less peak memory** than loading all rows at once.
- [**Mini Agent Telemetry Lab**](https://github.com/aluiziolira/mini-agent-telemetry-lab) uses Django and PostgreSQL to ingest traces, recognize duplicate submissions, and reject new spans after a run closes.

## Technical focus

- **Python backends** — asyncio, Django, Django REST Framework, FastAPI, pytest
- **Distributed systems** — queues, bounded concurrency, backpressure, idempotency, retries, checkpointing
- **Data storage** — PostgreSQL, Amazon RDS and Aurora, SQLAlchemy, asyncpg, Redis
- **AWS and delivery** — ECS Fargate, Lambda, SQS, SNS, EventBridge, S3, Kinesis, Glue, Athena, CloudWatch, Terraform, Docker, CI/CD

## Credentials

<p>
<a href="https://www.credly.com/badges/bf2c4386-88a8-4f25-8fe5-c3573b128273"><img src="https://images.credly.com/images/1a634b4e-3d6b-4a74-b118-c0dcb429e8d2/image.png" alt="AWS Certified Machine Learning Engineer - Associate badge" width="125" height="125"></a>
</p>

- [AWS Certified Machine Learning Engineer - Associate](https://www.credly.com/badges/bf2c4386-88a8-4f25-8fe5-c3573b128273) (February 2026 – February 2029)
- Courses completed in 2026 include [MCP: Advanced Topics](https://verify.skilljar.com/c/89absohofk4b) and [Claude Code in Action](https://verify.skilljar.com/c/bkqqi5i5qns6).
