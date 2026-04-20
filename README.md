# OpsView (BiMonitor) — Cursor Rules & Skills

Cursor IDE rules (`.mdc`) and development skills (`SKILL.md`) for the **BiMonitor/OpsView** consumer repository (`com.navis.bimonitor`).

## Usage

Clone this repo alongside your bimonitor workspace, or add it as a Cursor rules source:

```
.cursor/
├── rules/
│   └── bimonitor-rules.mdc   # Coding conventions, transformer pipeline, domain patterns
└── skills/
    └── SKILL.md              # Step-by-step recipes for common tasks
```

## What's Included

**Rules** — Project identity, package structure (500+ classes), 3-stage transformation pipeline, Kafka topics (6 topics), entity conventions (aux/OM/agg), business domains (vessel/yard/truck/rail/cargo/CHE/unit), feature flags, Flyway migrations, purge services, CSV-driven config, testing (158+ Spock tests), application bootstrap.

**Skills** — Add auxiliary entity, add OM entity, add 1st/2nd/agg-stage transformers, add aggregation service, add snapshot service, add purge service, add REST/CSV config, Flyway migrations, Spock tests, add a new business domain end-to-end (15-step recipe).

## Target Repository

- **Repo:** OpsView/BiMonitor (main BI consumer with rich domain model)
- **Stack:** Java 17, Spring Boot 3.3.3, Gradle 7.5.1, PostgreSQL, Kafka
- **Framework:** `com.navis.framework:bimonitor-framework:1.8`
- **Multi-module:** root `bimonitor` + `bimonitor-app`
