# Loki + Cloudflare R2 Reference

## Decision matrix

| Scenario | Recommended path | Development needed |
|---|---|---|
| New Kubernetes, Docker, VM, or application logs | Grafana Alloy -> Loki -> R2 -> Grafana | Mostly configuration |
| Application already emits JSON or structured logs | Alloy parsing/labeling -> Loki | Usually configuration; maybe minor app logging cleanup |
| Existing historical log files already in R2 | Replay/import into Loki, or query with DuckDB/ClickHouse/Trino | Importer needed if Loki is required |
| Long-term BI, SQL analytics, aggregations, reports | R2 + Parquet/Iceberg + SQL engine | Pipeline/configuration varies |
| Security search, dashboards, alerting, incident response | Loki is reasonable if label model is controlled | Configuration plus alert tuning |

## Reference architecture

```text
apps / pods / hosts / containers
  -> Grafana Alloy
  -> Loki distributor/ingester/query components
  -> Cloudflare R2 as S3-compatible object storage
  -> Grafana datasource, dashboards, alerts
```

R2 is the durable object store for Loki data. It is not a generic searchable file browser for arbitrary bucket contents.

## R2 storage configuration shape

Verify exact keys against the Loki version or Helm chart in use. The standalone Loki config commonly looks like:

```yaml
schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: index_
        period: 24h

storage_config:
  aws:
    endpoint: https://<account-id>.r2.cloudflarestorage.com
    bucketnames: <bucket-name>
    access_key_id: <r2-access-key-id>
    secret_access_key: <r2-secret-access-key>
    s3forcepathstyle: true
    region: auto
```

For Helm deployments, map these values into the chart's current `loki.storage`, `loki.schemaConfig`, or equivalent values. Confirm chart keys in the official Grafana Loki Helm docs because chart values change across releases.

## Collector guidance

Prefer Grafana Alloy for new log collection. Typical sources:

- Kubernetes pod logs
- Docker/container logs
- VM file logs
- systemd journal logs
- Application stdout/stderr

Keep parsing near the collector when it helps normalize labels and extract timestamps. Keep labels low-cardinality. Preserve high-cardinality fields in log bodies where they can still be searched.

## Historical R2 logs

Do not say "just point Loki at the bucket" for arbitrary existing files. Choose one:

- **Replay into Loki**: Build a small importer that reads R2 objects, parses records, preserves original timestamps, batches writes to Loki's push API, and tracks checkpoints.
- **Use data-lake analytics**: Convert JSON/CSV logs to Parquet or Iceberg and query via DuckDB, ClickHouse, Trino, Snowflake, Athena-compatible tools, or Cloudflare-native SQL/Data Catalog options.
- **Hybrid**: Keep recent operational logs in Loki and historical analytics in a SQL/data-lake system.

## Minimal rollout checklist

1. Create R2 bucket and scoped access keys.
2. Deploy Loki with TSDB storage and R2 S3 endpoint.
3. Enable compactor, retention, and limits appropriate to expected ingest volume.
4. Deploy Alloy collectors.
5. Define labels and parsing rules.
6. Add Grafana datasource.
7. Build starter dashboards and alert rules.
8. Load-test ingest and query performance.
9. Verify retention deletion behavior and backup expectations.
10. Document the historical-log path separately from the live-log path.

## Common pitfalls

- Treating Loki as Elasticsearch. Loki is label-first and time-series oriented.
- Creating high-cardinality labels from request IDs, users, IPs, or raw paths.
- Assuming R2 bucket files are automatically searchable.
- Mixing historical analytics and incident-response search into one undifferentiated requirement.
- Skipping retention, compactor, and limits configuration.
- Starting a new Promtail design instead of using Alloy.

## Useful official docs to verify

- Grafana Loki storage and configuration docs
- Grafana Loki Helm chart docs
- Grafana Alloy log collection docs
- Cloudflare R2 S3-compatible API docs
- Cloudflare Logpush, Pipelines, R2 SQL, and R2 Data Catalog docs when Cloudflare-native logs are involved
