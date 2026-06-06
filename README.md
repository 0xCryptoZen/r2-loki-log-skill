# R2 Loki Log Skill

Agent skills for designing a Grafana Loki logging service that uses Cloudflare R2 as Loki's S3-compatible object store.

This repository packages the same guidance for two agent environments:

| Environment | Skill directory | Notes |
| --- | --- | --- |
| Codex | `codex/r2-loki-log-service` | Includes `agents/openai.yaml` UI metadata. |
| Claude-compatible skills | `claude/r2-loki-log-service` | Standard `SKILL.md` plus references. |

The skill helps an agent decide when Loki is the right tool, how to connect Loki to Cloudflare R2, what can be solved with configuration, and when a different log analytics path is a better fit.

## When To Use It

Use this skill when you need to plan or review:

- Loki storage backed by Cloudflare R2.
- Grafana dashboards and alerting for live or near-real-time logs.
- Grafana Alloy collection for Kubernetes, Docker, VM, systemd, or application logs.
- A decision between Loki and alternatives such as DuckDB, ClickHouse, Trino, OpenSearch, Cloudflare R2 SQL, or a Parquet/Iceberg data lake.
- A distinction between configuration-only work and custom development.

Do not use it to claim that Loki can directly search arbitrary historical files already stored in an R2 bucket. In that case, the skill steers the agent toward a replay/import pipeline or a data-lake analytics design.

## Install

For Codex, copy the Codex skill package into your Codex skills directory:

```bash
cp -R codex/r2-loki-log-service ~/.codex/skills/
```

For Claude-compatible skill setups, copy the Claude package into the skills directory used by that environment:

```bash
cp -R claude/r2-loki-log-service ~/.agents/skills/
```

Adjust the destination path if your agent runtime uses a different skills directory.

## Example Prompts

```text
Use $r2-loki-log-service to design a Loki logging service backed by Cloudflare R2.
```

```text
We have Kubernetes application logs and want Grafana dashboards with low-cost long-term storage on R2. Is this configuration-only or custom development?
```

```text
We already have JSON.gz logs in a Cloudflare R2 bucket. Should we use Loki, ClickHouse, DuckDB, or something else?
```

## What The Skill Encodes

The skill guides the agent through four decisions before proposing an architecture:

1. Identify the log source: Kubernetes, Docker, VM files, application stdout/stderr, Cloudflare Logpush, or historical R2 files.
2. Decide whether Loki fits the actual workflow: search, dashboards, alerting, and time-ranged log streams versus SQL analytics and reporting.
3. Pick a deployment shape: single binary for small proof-of-concept work, or Loki Helm deployments for production/Kubernetes.
4. Design storage, collection, labels, retention, dashboards, and the historical-log path without treating R2 as a generic searchable log bucket.

The reference material includes a decision matrix, R2 storage configuration shape, collector guidance, historical-log options, rollout checklist, and common pitfalls.

## Repository Layout

```text
.
├── codex/
│   └── r2-loki-log-service/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           └── loki-r2.md
└── claude/
    └── r2-loki-log-service/
        ├── SKILL.md
        └── references/
            └── loki-r2.md
```

## Maintainer Notes

The Codex and Claude skill packages are intentionally parallel. When changing core guidance, update both:

- `codex/r2-loki-log-service/SKILL.md`
- `codex/r2-loki-log-service/references/loki-r2.md`
- `claude/r2-loki-log-service/SKILL.md`
- `claude/r2-loki-log-service/references/loki-r2.md`

If current Loki versions, Helm chart values, Promtail deprecation status, or Cloudflare product names matter, verify them against official Grafana and Cloudflare documentation before publishing updated guidance.

## License

MIT. See [LICENSE](LICENSE).
