<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand-kit/banner/xagent-banner-github-dark-mode@2x.png">
    <source media="(prefers-color-scheme: light)" srcset="brand-kit/banner/xagent-banner-github-light-mode@2x.png">
    <img alt="XAgent logo" src="brand-kit/banner/xagent-banner-github@2x.png">
  </picture>
</div>

**English** | [Русский](./README.ru.md)

# XAgent for PostgreSQL

Why did a report slow down? Which session holds the lock? Where did replication stop?
XAgent is an AI agent that monitors PostgreSQL, investigates problems and suggests fixes. Ask a question in chat,
schedule regular checks or let an alert from your monitoring system start an investigation.

[Install](#install) · [Quick start](./docs/en/quick-start.md) · [What's new in 0.8.0](./docs/en/changelog.md) · [Download](https://github.com/vbp1/pgxagent/releases/latest)

This repository hosts the installer, release archives and documentation. The source code lives
separately. XAgent is [free to use](#licensing), including in production.

## Two minutes of XAgent

The sales report has become slow. The agent finds the dropped index, proposes one command, a person
allows it, and the report is fast again. Narrated demo, two minutes:

https://github.com/user-attachments/assets/c5698ed8-3011-4e56-b904-f45dccab0e4f

The same walk without sound, in short:

![The agent proposes CREATE INDEX, a person allows it, the report is fast again](docs/images/demo-en.gif)

## Key features

- **Find out why a query slowed down.** XAgent examines the execution plan, checks locks, compares
  VictoriaMetrics data with VictoriaLogs entries and consults the bundled PostgreSQL 15–19 manuals.
- **Guide an investigation in chat.** Send a clarification while the agent works or pause the investigation.
  The answer is saved even if you close the tab. Long reads can run in the background. You can cancel
  them or wait for the result in the same chat.
- **Schedule database checks.** Pick one of 19 built-in playbooks or write your own. For example,
  check which partitions slow down queries and which need maintenance. Adaptive schedules check more
  often after an alert and less often after a clean run.
- **Track an incident through resolution.** An Alertmanager [webhook](./docs/en/webhooks.md) starts
  an investigation in a dedicated chat. Follow-up checks confirm the problem on the same record.
  XAgent records why it closed the incident and sends updates by email, Mattermost or Slack.
- **Trace replication failures.** The cluster diagram shows where each replica gets its data, including
  cascading replicas. It flags lag or a missing source even when the primary is healthy. The chat
  keeps a snapshot of the diagram from the time of the check.
- **Approve changes in chat.** Changes are off by default for each database. When enabled, XAgent
  shows the proposed command, risks and expected locks. An operator or project owner must approve
  the change. Experimental SQL mode lets authorized users ask questions about table data in plain language.

[Roles and grants](./docs/en/rbac.md) control access to databases and tools. Keep a chat private,
review team activity in the project log and track token usage by database and playbook. Use the
[REST API](./docs/en/rest-api.md) with service accounts for automation or add tools through MCP servers.

## How XAgent differs from xataio/agent

XAgent is a fork of [Xata Agent](https://github.com/xataio/agent). The original already supported
chat about a specific database, log and metric analysis, custom playbooks and scheduled checks.

| Area        | Xata Agent                                                             | XAgent 0.8                                                                                           |
| ----------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Deployment  | Self-hosting with Docker Compose and a choice of cloud models          | Offline archive with container images and local model support for isolated networks                  |
| Diagnostics | Amazon RDS and Aurora logs and metrics through CloudWatch              | VictoriaLogs, VictoriaMetrics and replication diagrams for Patroni clusters or manually listed nodes |
| Fixes       | Preset diagnostic queries and recommendations for indexes and settings | SQL checked against the node’s PostgreSQL version and approved changes run from chat                 |
| Monitoring  | Run history and Slack notifications                                    | One record per incident, adaptive intervals and investigations triggered by incoming alerts          |
| Access      | OAuth sign-in                                                          | Four roles, database and tool grants, and a project activity log                                     |

![Alerts: one record per problem, not per run](docs/images/alerts-dark.png)

## Pilots and partnerships

XAgent is looking for teams to run it on real databases and say what breaks. To talk about a pilot,
an integration with your PostgreSQL offering or anything else: open an issue in this repository or
write to the address on the author's GitHub profile.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/vbp1/pgxagent/main/install.sh | bash
```

The script downloads the newest release, checks it against the published checksum, unpacks it, and
prints the command to run next. It stops there on purpose: the installer asks questions (the port, the
database credentials, which model provider to use) and needs a terminal to ask them on.

Use the directory printed by the script. For version 0.8.0, run

```sh
cd xagent-0.8.0
./xagent-installer verify
sudo ./xagent-installer install --path /opt/xagent --up
```

**Upgrading from 0.7.0?** Select a full backup during the [upgrade](./docs/en/install-guide.md#updating).
On first start, 0.8.0 encrypts stored connection details and integration secrets. Save the
[encryption key](./docs/en/install-guide.md#database-encryption-key) separately. Even a full backup
excludes the key. Without it you cannot recover encrypted data.

## Which archive

[Release 0.8.0](https://github.com/vbp1/pgxagent/releases/tag/v0.8.0) includes two archives for Linux x86-64.

- [**Online**](https://github.com/vbp1/pgxagent/releases/download/v0.8.0/xagent-0.8.0-linux-amd64-online.zip) (36 MB) downloads container images during installation.
- [**Offline**](https://github.com/vbp1/pgxagent/releases/download/v0.8.0/xagent-0.8.0-linux-amd64-offline.zip) (431 MB) includes the images. Download it on a connected machine and transfer it to the isolated network.

## Checking what you downloaded

The script checks the archive automatically. For a manual download, place the [checksum file](https://github.com/vbp1/pgxagent/releases/download/v0.8.0/SHA256SUMS-0.8.0.txt) from
the same release alongside the archive. For the online archive, run

```sh
grep -F 'xagent-0.8.0-linux-amd64-online.zip' SHA256SUMS-0.8.0.txt | sha256sum -c -
```

The installer’s `verify` command checks the extracted files against the manifest inside the archive.

## Documentation

The guides are in [`docs/`](./docs), in English ([`docs/en`](./docs/en)) and in Russian
([`docs/ru`](./docs/ru)).

| Guide                                                                    | What it covers                                                      |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| [Quick start](./docs/en/quick-start.md)                                  | First run: connect a database, ask the first question               |
| [Installation](./docs/en/install-guide.md)                               | Requirements, both archives, install, update, exit codes            |
| [Targets](./docs/en/targets.md)                                          | Adding the databases XAgent watches                                 |
| [Roles and access](./docs/en/rbac.md)                                    | Roles, database access, chat visibility and tool grants             |
| [Webhooks](./docs/en/webhooks.md)                                        | Receiving alerts from external monitoring systems                   |
| [REST API](./docs/en/rest-api.md)                                        | Service accounts, managing targets and schedules, reading incidents |
| [Example playbook](./docs/en/example-playbook-proactive-health-check.md) | A worked playbook, as something to copy from                        |
| [What's new](./docs/en/changelog.md)                                     | What changed in this release                                        |
| [Known issues](./docs/en/known-issues.md)                                | Known issues of this release and how to work around them            |

## What you need

|                | Minimum | Recommended      |
| -------------- | ------- | ---------------- |
| OS             | Linux   | Ubuntu 22.04 LTS |
| Docker Engine  | 20.10+  | 24.0+            |
| Docker Compose | v2.0+   | v2.20+           |
| RAM            | 4 GB    | 8-16 GB          |
| Disk           | 15 GB   | 30+ GB           |

Connect a model through an OpenAI-compatible API or LiteLLM. We recommend DeepSeek Flash for speed
and consistent results in the cloud, or Qwen4 35B A3B for local use or lower token consumption.
See the [installation guide](./docs/en/install-guide.md) for setup instructions.

XAgent does not install Docker. If Docker is not on the machine, install it the way your distribution
recommends first.

## Releases

Every version is published on the [releases page](https://github.com/vbp1/pgxagent/releases), with both
archives and their checksums.

## Licensing

XAgent is free to use, including in production and for commercial purposes, on any number of servers
and databases. You may not resell it, redistribute it to third parties or offer it as a hosted service.
The full terms are in [LICENSE.md](./LICENSE.md).

XAgent is a fork of [xataio/agent](https://github.com/xataio/agent), now archived. Code derived from
the upstream project remains under the Apache License 2.0; see
[LICENSE-APACHE-2.0](./LICENSE-APACHE-2.0).
