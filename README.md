# Udayan Pawar

DevOps engineer at [ESDS Software Solution](https://www.esds.co.in). In open source I find and fix correctness bugs in data infrastructure: Apache Arrow and ADBC, observability databases, and the Rust, Go and Python libraries around them.

**Focus:** Apache Arrow / ADBC and Rust data infra · observability (Prometheus, OpenTelemetry, PromQL) · DevOps

## Open source

50 merged pull requests in 12 projects I don't maintain (Nov–Dec 2026). Most fix a wrong result, a crash or a hang that users can hit, and ship with a regression test.

**Selected fixes**

- **Arrow ADBC** — [#5135](https://github.com/apache/arrow-adbc/pull/5135): the Go Flight SQL driver dropped the first endpoint's rows and then hung when FlightInfo had no schema.
- **GreptimeDB** — [#10718](https://github.com/GreptimeTeam/greptimedb/pull/10718): writes racing an auto-created table were rejected or lost; inserts now reconcile with the table that won.
- **Prometheus client_golang** — [#2282](https://github.com/prometheus/client_golang/pull/2282): Gather through wrapped registries is ~44% faster for a 1000-child vector (one wrapped `Desc` reused per run).
- **arrow-rs** — [#12334](https://github.com/apache/arrow-rs/pull/12334): IPC files embed a valid IPC stream again, as the spec requires (issue open since 2024); [#12365](https://github.com/apache/arrow-rs/pull/12365): fixed a `take` regression from 60.1.0.
- **GreptimeDB PromQL** — [#11052](https://github.com/GreptimeTeam/greptimedb/pull/11052): a zero or negative `query_range` step panicked the server; [#11155](https://github.com/GreptimeTeam/greptimedb/pull/11155): `/api/v1/series` returned each series many times.
- **ParadeDB** — [#7426](https://github.com/paradedb/paradedb/pull/7426): `auto_explain` segfaulted the Postgres backend on Join and Aggregate scans.
- **Prefect** — [#24131](https://github.com/PrefectHQ/prefect/pull/24131): a shell task writing more than 64 KiB to stderr hung its flow run forever.
- **SedonaDB** — [#1654](https://github.com/apache/sedona-db/pull/1654): line-covers-line predicates could loop forever or return true for lines that aren't covered.

| Project | Merged | Areas |
|---|---:|---|
| [GreptimeDB](https://github.com/GreptimeTeam/greptimedb/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) (+ [jsonb](https://github.com/GreptimeTeam/jsonb/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged)) | 18 + 1 | PromQL and Prometheus API, SQL planner, ingestion, storage |
| [Apache Arrow (arrow-rs)](https://github.com/apache/arrow-rs/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 6 | casts, decimals, IPC, `take`, Variant |
| [ParadeDB](https://github.com/paradedb/paradedb/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 5 | Postgres custom scans |
| [Prefect](https://github.com/PrefectHQ/prefect/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 5 | schedules, events, shell tasks |
| [Apache Arrow ADBC](https://github.com/apache/arrow-adbc/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 3 | Go Flight SQL driver, Rust driver manager and FFI |
| [SQLGlot](https://github.com/tobymao/sqlglot/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 3 | Spark / Presto → DuckDB transpiling |
| [Prometheus client_golang](https://github.com/prometheus/client_golang/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 2 | Gather performance, docs |
| [Apache SedonaDB](https://github.com/apache/sedona-db/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 2 | geometry predicates |
| [LanceDB](https://github.com/lancedb/lancedb/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) / [Lance](https://github.com/lance-format/lance/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 2 + 2 | schemas, merge_insert, scans, Python errors |
| [Apache Paimon Rust](https://github.com/apache/paimon-rust/pulls?q=is%3Apr+author%3Adayan02dev+is%3Amerged) | 1 | streaming reads |

In review: [GreptimeDB #11827](https://github.com/GreptimeTeam/greptimedb/pull/11827) (refuse unappliable rows before the WAL append), [Prometheus #21075](https://github.com/prometheus/prometheus/pull/21075) (duplicate native histograms), [arrow-rs #12864](https://github.com/apache/arrow-rs/pull/12864) (Avro REE writer, approved), [client_golang #2310](https://github.com/prometheus/client_golang/pull/2310) (approved), [OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go/pulls?q=is%3Apr+author%3Adayan02dev) (span `End` race, test deflake), [Lance](https://github.com/lance-format/lance/pull/14087) and [LanceDB](https://github.com/lancedb/lancedb/pull/7696).

<details>
<summary>All 50 merged PRs, one line each</summary>

**Apache Arrow — arrow-rs**
- [#12242](https://github.com/apache/arrow-rs/pull/12242) `null_if_overflow_precision` keeps the decimal's precision and scale (`9.9` had come back as `0.0000000099`).
- [#12246](https://github.com/apache/arrow-rs/pull/12246) `cast_to_variant` rejects unsupported types on empty or all-null input too.
- [#12258](https://github.com/apache/arrow-rs/pull/12258) Date64 → Date32 casts floor pre-1970 values instead of landing on the next day.
- [#12334](https://github.com/apache/arrow-rs/pull/12334) IPC files pad the magic to 8 bytes so they embed a valid IPC stream.
- [#12365](https://github.com/apache/arrow-rs/pull/12365) `take` with null indices works on structs / fixed-size lists with run-end-encoded or union children.
- [#12491](https://github.com/apache/arrow-rs/pull/12491) Timestamp parsing accepts signed extended years (`+10999-12-31`, `-0001-01-01`).

**Apache Arrow — ADBC**
- [#5135](https://github.com/apache/arrow-adbc/pull/5135) Go Flight SQL driver reads every endpoint when FlightInfo has no schema.
- [#5136](https://github.com/apache/arrow-adbc/pull/5136) Rust driver manager doesn't panic on non-ASCII after the URI colon.
- [#5142](https://github.com/apache/arrow-adbc/pull/5142) Rust FFI keeps the driver status, vendor code and SQLSTATE when the message isn't UTF-8.

**GreptimeDB**
- [#11052](https://github.com/GreptimeTeam/greptimedb/pull/11052) `query_range` / TQL reject bad steps instead of panicking.
- [#11154](https://github.com/GreptimeTeam/greptimedb/pull/11154) `/api/v1/series` omits NULL tags instead of reporting `"Null"`.
- [#11155](https://github.com/GreptimeTeam/greptimedb/pull/11155) `/api/v1/series` returns each series once.
- [#11169](https://github.com/GreptimeTeam/greptimedb/pull/11169) Native-histogram `sum`/`avg` over one sample keeps a `-0.0` sum, as Prometheus does.
- [#11167](https://github.com/GreptimeTeam/greptimedb/pull/11167) Remote write / OTLP: one unresolvable exemplar source no longer fails the whole batch.
- [#10386](https://github.com/GreptimeTeam/greptimedb/pull/10386) Long `UNION ALL` chains no longer overflow the stack.
- [#10397](https://github.com/GreptimeTeam/greptimedb/pull/10397) Range queries over a CTE or subquery alias no longer fail with "table not found".
- [#10908](https://github.com/GreptimeTeam/greptimedb/pull/10908) RANGE puts pre-1970 micro/nanosecond rows in the right slot.
- [#10736](https://github.com/GreptimeTeam/greptimedb/pull/10736) An invalid `DECIMAL` precision or scale returns an error instead of panicking.
- [#10951](https://github.com/GreptimeTeam/greptimedb/pull/10951) Same for gRPC column types, which had also truncated precision silently.
- [#11051](https://github.com/GreptimeTeam/greptimedb/pull/11051) H3 functions return NULL for a NULL `k` or `pos` instead of hitting `unreachable!()`.
- [#11153](https://github.com/GreptimeTeam/greptimedb/pull/11153) Displayed SQL keeps quoted names quoted, so it parses back to the same statement.
- [#11168](https://github.com/GreptimeTeam/greptimedb/pull/11168) Prepared `INSERT` in UTC sessions accepts the same timestamps as a direct `INSERT`.
- [#10718](https://github.com/GreptimeTeam/greptimedb/pull/10718) Inserts reconcile with tables auto-created by a concurrent writer.
- [#10726](https://github.com/GreptimeTeam/greptimedb/pull/10726) Deleted values no longer reappear in `last_non_null` reads before flush.
- [#10443](https://github.com/GreptimeTeam/greptimedb/pull/10443) Filters treat `-0.0` and `+0.0` as equal, so rows don't vanish from `= 0` after a flush.
- [#10481](https://github.com/GreptimeTeam/greptimedb/pull/10481) + [jsonb#4](https://github.com/GreptimeTeam/jsonb/pull/4) Out-of-range JSON integers are rejected instead of rounded to a float.
- [#10491](https://github.com/GreptimeTeam/greptimedb/pull/10491) Pipeline dry-run reports its row limit instead of "data is required".

**Prometheus client_golang**
- [#2282](https://github.com/prometheus/client_golang/pull/2282) Wrapped registries reuse one wrapped `Desc` per run of metrics: faster Gather.
- [#2272](https://github.com/prometheus/client_golang/pull/2272) Remote-write examples compile against the current API.

**ParadeDB**
- [#7426](https://github.com/paradedb/paradedb/pull/7426) `auto_explain` no longer segfaults on Aggregate / Join Scan.
- [#7427](https://github.com/paradedb/paradedb/pull/7427) PL/pgSQL variables keep their values in generic plans.
- [#7444](https://github.com/paradedb/paradedb/pull/7444) Cursors resume a serial Join / Aggregate Scan instead of restarting it.
- [#7871](https://github.com/paradedb/paradedb/pull/7871) `SELECT DISTINCT … ORDER BY <expression>` sorts correctly.
- [#8138](https://github.com/paradedb/paradedb/pull/8138) Values of type `name` are read and written correctly.

**Prefect**
- [#23853](https://github.com/PrefectHQ/prefect/pull/23853) A null byte in one event no longer makes PostgreSQL reject the whole batch.
- [#23856](https://github.com/PrefectHQ/prefect/pull/23856) Schedule parameter overrides are hydrated on every write path.
- [#23869](https://github.com/PrefectHQ/prefect/pull/23869) Redeploying keeps a paused schedule paused.
- [#24131](https://github.com/PrefectHQ/prefect/pull/24131) `shell_run_command` can't hang on large stderr.
- [#23893](https://github.com/PrefectHQ/prefect/pull/23893) `@flow(task_runner=…)` type hints accept every documented runner.

**Apache SedonaDB, Apache Paimon Rust, Lance, LanceDB**
- [sedona-db#1653](https://github.com/apache/sedona-db/pull/1653) `ST_Touches` is false for overlapping collinear lines that share an endpoint.
- [sedona-db#1654](https://github.com/apache/sedona-db/pull/1654) Line-covers-line predicates terminate and check every segment.
- [paimon-rust#1621](https://github.com/apache/paimon-rust/pull/1621) Streaming reads deliver `INSERT OVERWRITE` rows of append tables, as the Java reader does.
- [lance#11092](https://github.com/lance-format/lance/pull/11092) Filtered scans with `limit`/`offset` return the right rows for mixed index predicates.
- [lance#13941](https://github.com/lance-format/lance/pull/13941) UDF exceptions reach the caller, and exhausted write retries raise `CommitConflictError`.
- [lancedb#5036](https://github.com/lancedb/lancedb/pull/5036) Reopening a table with `exist_ok` accepts Lance's normalised schema.
- [lancedb#5297](https://github.com/lancedb/lancedb/pull/5297) `merge_insert` accepts nullable input on tables with a primary key.

**SQLGlot**
- [#9087](https://github.com/tobymao/sqlglot/pull/9087) Presto `SLICE` → DuckDB treats the third argument as a length.
- [#9091](https://github.com/tobymao/sqlglot/pull/9091) Spark `LATERAL VIEW OUTER` → DuckDB keeps rows with empty arrays.
- [#9173](https://github.com/tobymao/sqlglot/pull/9173) Hive/Spark `SSS` maps to milliseconds.

</details>

## Experience

**ESDS Software Solution Ltd.** — DevOps engineer. Engineering lead on EnTAL, an autonomous hiring project: LangChain / LangGraph agents and Go microservices on AWS.

**Education** — B.Tech in Computer Science, Manipal University Jaipur (2023–2027), on a full scholarship from ESDS.

**Tools** — Rust, Go, Python · AWS, Docker, Kubernetes, Terraform, Ansible, GitHub Actions, Jenkins · Prometheus, Grafana, OpenTelemetry

## Contact

[LinkedIn](https://www.linkedin.com/in/udayan-pawar-30b476282) · udayanpawar03@gmail.com
