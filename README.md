# R2 Loki Log Skill

Agent skills for designing a Grafana Loki log viewing and analysis service backed by Cloudflare R2.

This repository contains two equivalent skill packages:

- `codex/r2-loki-log-service`: Codex skill version with `agents/openai.yaml` metadata.
- `claude/r2-loki-log-service`: Claude/Anthropic-style skill version with standard `SKILL.md` and references.

The skill helps an agent decide when Loki is the right fit, how to connect Loki to Cloudflare R2 through S3-compatible object storage, and when to recommend alternatives such as DuckDB, ClickHouse, Trino, OpenSearch, Cloudflare R2 SQL, or a Parquet/Iceberg data-lake path.

## What It Covers

- Choosing between Loki, Cloudflare-native log tools, and data-lake analytics.
- Distinguishing configuration-only setups from work that needs custom development.
- Using Grafana Alloy for new log collection.
- Configuring Loki with TSDB storage and Cloudflare R2.
- Avoiding high-cardinality Loki labels.
- Handling existing historical logs already stored in R2.
- Producing rollout checklists and architecture guidance for new logging services.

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

## Install

For Codex, copy the Codex skill directory into your Codex skills directory:

```bash
cp -R codex/r2-loki-log-service ~/.codex/skills/
```

For Claude-compatible skill setups, copy the Claude skill directory into the skills location used by your Claude environment:

```bash
cp -R claude/r2-loki-log-service ~/.agents/skills/
```

Adjust the destination if your environment uses a different skills directory.

## Example Prompts

```text
Use $r2-loki-log-service to design a Loki logging service backed by Cloudflare R2.
```

```text
We have application logs in Kubernetes and want Grafana dashboards with cheap long-term storage on R2. Do we need custom development?
```

```text
We already have JSON.gz logs in a Cloudflare R2 bucket. Should we use Loki or ClickHouse?
```

## Core Guidance Encoded In The Skill

Use Loki when the goal is live or near-real-time log search, dashboards, and alerting over structured log streams. In that model, R2 is Loki's durable object store, not a generic searchable file browser.

Do not assume Loki can directly query arbitrary historical files already sitting in an R2 bucket. For that scenario, either build an importer that replays records into Loki with original timestamps, or use a data-lake/SQL path such as DuckDB, ClickHouse, Trino, Parquet/Iceberg, or Cloudflare R2 SQL/Data Catalog.

## Validation

The skill files include required frontmatter, concise instructions, and a one-level reference file:

- `SKILL.md`: trigger description and core workflow.
- `references/loki-r2.md`: decision matrix, configuration shape, rollout checklist, and pitfalls.
- `agents/openai.yaml`: Codex UI metadata for the Codex version.

## License

No license has been selected yet. Add a license before distributing this repository publicly.
