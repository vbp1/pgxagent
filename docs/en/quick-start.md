# Quick Start Guide

Once XAgent is installed and running, set it up with the steps below.

## 1. Create a project

1. Open the web interface: `https://<host>:<port>` (port `8080` by default) and sign in. On the first open, create the superadmin account - see [First sign-in](install-guide.md#5-first-sign-in)
2. With no projects yet, the page shows the project form right away; later, click **Create Project** above the project list
3. Fill in:
   - **Create a new project** (**Project Name** in the later form) - any name you like (for example, `production`)
   - **Resource Provider** - `Other`
4. Click **Create project** (**Create** in the later form)

## 2. Set up the models

Go to **Models** (project side menu).

1. Click **Probe** next to the available models - XAgent checks the connection and the supported capabilities (Tool Calling, Structured Output, Reasoning)
2. Turn on the models you need with the switch in the **Enabled** column
3. Click **Set as default** on one model - it is used for new chats and for monitoring jobs

> **Tip**: set the model context window by clicking its value in the **Context** column: `120k`.

## 3. Connect a database

### Preparation on the PostgreSQL side

Before you add a target, prepare the PostgreSQL server.

#### 1. Create a user and grant privileges

```sql
-- Create a dedicated user
CREATE USER xagent WITH PASSWORD '<strong_password>';

-- Read system statistics (pg_stat_activity, pg_locks, pg_settings,
-- pg_stat_replication, pg_stat_wal and others)
GRANT pg_monitor TO xagent;

-- Read data from user tables (PostgreSQL 14+)
-- Needed for: reading pg_stats (column statistics), EXPLAIN on queries,
-- table structure analysis, data sampling, SQL Query SubAgent
GRANT pg_read_all_data TO xagent;
```

> **Restricted access**: instead of `pg_read_all_data` you can grant access to specific schemas, but that limits what the agent can do:
>
> ```sql
> GRANT USAGE ON SCHEMA public TO xagent;
> GRANT SELECT ON ALL TABLES IN SCHEMA public TO xagent;
> ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO xagent;
> ```
>
> With that setup the following stop working: EXPLAIN on queries against other schemas, column statistics (`pg_stats`) outside the allowed schemas, and the SQL Query SubAgent for tables outside the allowed schemas.

#### 2. Set up the pg_stat_statements extension

The `pg_stat_statements` extension is **required** - without it the agent cannot analyse slow queries or build execution plans by queryId.

Add this to `postgresql.conf`:

```ini
shared_preload_libraries = 'pg_stat_statements'
```

> After changing `shared_preload_libraries`, PostgreSQL must be **restarted**.

Then create the extension in the target database:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Optionally, for a more precise index bloat analysis:

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
```

#### 3. Machine Name

To match a target with its logs (VictoriaLogs), metrics (VictoriaMetrics) and alerts (Webhooks), XAgent uses the **machine name** - the **Machine Name** field of the target. Set it by hand when you add or edit the target: this is the name the server publishes its logs and metrics under (usually the host FQDN, for example the output of `hostname -f`). The field is optional - you can leave it empty and fill it in later; until it is set, logs and metrics are not matched for that target.

> **PostgreSQL cluster**: if you run a cluster (Patroni, Pacemaker/Corosync, repmgr and so on), you have two options. For full monitoring of every node, add a target of type **Patroni** (nodes and roles are discovered automatically) or **Generic Cluster** (you list the nodes yourself) - see [targets.md](targets.md). If you only care about the current primary, it is simpler to create a **standalone target pointing at the VIP address** and bound to the primary role: the agent always works with the current primary, even after a failover or switchover. The machine name is set by hand for every cluster node as well.

> **PostgreSQL 15**: the `EXPLAIN (GENERIC_PLAN)` option is available from PostgreSQL 16 on. On PostgreSQL 15 the agent cannot build plans for parameterised queries from `pg_stat_statements` (queries with `$1`, `$2`, ...), but it says so instead of breaking.

### Add a target to XAgent

1. Go to **Targets** → **Add New Target**
2. Leave the type as **Standalone** (a single database) and fill in:
   - **Target Name** - the target name (for example, `prod-primary`)
   - **Connection String** - the connection string: `postgres://xagent:<password>@<host>:5432/<database>`
3. XAgent then:
   - Checks the connection
   - Collects information about the database (tables, extensions, settings)

> Besides a single database you can add a **cluster** (Generic or Patroni). For more on the target model, see [targets.md](targets.md).

For the agent to read the target's metrics and logs:

1. Set the **Machine Name** (see above) and switch on **Enable Metrics Access** and **Enable Log Access** in the target form.
2. Switch on the MCP servers `victoriametrics` and `victorialogs` in the **MCP** section of the side menu. They are off after installation.
3. Switch them on in the project: **Settings → Roles**, the **Project tools (MCP)** card.

Without steps 2 and 3 the agent gets a refusal on its very first call to metrics or logs.

## 4. Set up monitoring (optional)

Go to **Monitoring** → **Add Schedule**.

Schedule settings:

| Setting                | What it means                                                                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Database**           | Pick a target from the list                                                                                                                                      |
| **Playbook**           | The analysis scenario (for example, `generalTroubleshooting`)                                                                                                    |
| **Model**              | The LLM model that runs it                                                                                                                                       |
| **Schedule Type**      | `cron` (a fixed schedule - visual builder or a hand-written cron expression) or `automatic` (enter both intervals in whole minutes from 1 to 2147483647, with the maximum at least as large as the minimum. Set equal values for a fixed interval) |
| **Time Range**         | How far back logs and metrics are analysed (`15m`, `1h`, `6h`, `24h`, `7d`, `30d`)                                                                               |
| **Notification Level** | Notification level: `info`, `warning`, `alert`                                                                                                                   |

Problems the agent finds become **incident records** in the **Alerts** section. A record is opened once and closed once - a later run that finds the same problem appends a confirmation to the existing record instead of opening a new one. A record is always closed with a stated reason: the problem is gone, the level dropped below the notification threshold, a person closed the record, the source was deleted (schedule, target or webhook), or the investigation never reached a conclusion. Channels enabled under **Notifications** receive messages when a record opens and closes.

#### When will the next automatic check run?

New schedules start at the minimum. To let an older schedule change its interval, edit it, turn on **Use adaptive intervals** and save. Until then, checks continue at the minimum. With the public API, send both `minInterval` and `maxInterval` in one update to confirm the limits.

- No issues: use the maximum. A confirmed alert takes priority and sets the minimum.
- Warning: use the geometric mean, rounded to the nearest minute. For 5–60 minutes, that is 17 minutes.
- A failed or incomplete check, or no data: retry at the shorter of the previous and warning intervals. If the owner has lost access, keep the previous interval and retry access without running the playbook.

Open the interval under **Schedule** to see how **Next Run** was calculated. The scheduler counts from the start of the check and skips deadlines that passed while it ran. When the interval grows, a one-time offset spreads checks out. For example, a change from 5 to 10 minutes with a 2-minute offset gives a first wait of 8 minutes, then 10 if the interval stays the same.

Re-enabling a schedule or changing its target, playbook, schedule type or limits restarts automatic checks at the minimum. Editing notification text alone does not move the next check.

### Check token usage

Open **Monitoring** → **Token usage**. Choose a period in your time zone. Group checks by **Database** or **Playbook**, then expand a row to see the breakdown. Only databases whose history you can read contribute to the totals.

Each scheduled check that called a model counts once, even if it later failed. **Total tokens** includes all known usage. **Avg tokens / check** includes only checks with usage for every call. Both include estimates (`≈`). A dash means unknown, not zero.

Usage stays with the original database and playbook for 90 days, even after a report or schedule is deleted. Deleting the database removes its usage. Tracking starts on the date shown on the page. If recording fails, monitoring continues and the history warns that usage may be incomplete.

### Run a playbook by hand

There are two ways to run a playbook:

1. **From the UI**: in the **Playbooks** section click the run button next to the playbook, then pick a target and a model
2. **From the chat**: open a chat, pick a target and a model, then type `Run playbook generalTroubleshooting`

The agent works through every step of the playbook and shows the result.

### Write your own playbook

1. Go to **Playbooks** → **Create Playbook**
2. Fill in:
   - **Name** - the playbook name (Latin letters, no spaces, for example `proactiveHealthCheck`)
   - **Description** - what it is for
   - **Content** - step-by-step instructions for the agent (in English)
   - **Allow Non-Interactive** - turn this on if the playbook will be used by schedules and webhooks
3. Click **Save**

An example playbook: [example-playbook-proactive-health-check.md](example-playbook-proactive-health-check.md)

## 5. Notifications (optional)

Open **Notifications** in the project side menu. Email, Mattermost and Slack are available.

1. Enable the channel on its card.
2. For Email, enter the server, port, connection security, sender and recipients. Enter credentials if the server requires authentication.
3. For Mattermost or Slack, enter the incoming webhook URL.
4. Save the settings and select **Send test**.
5. Check the last delivery result on the card.

The incident timeline shows delivery results per channel. A failed delivery includes its cause.

## 6. Set up webhooks (optional)

On an alert from AlertManager, the webhook runs an investigation playbook on its own.

Full instructions: [webhooks.md](webhooks.md)

## 7. Commands on the server (optional)

By default the agent only reads the database. If you want it to be able to **propose** a command that changes data or configuration, turn that on explicitly:

1. **Targets** → the target → **Settings** → the **Allow changes** switch
2. The person who approves commands needs the **operator** or **owner** role (roles are set in **Settings** → the **Members** tab)

How it works in practice:

1. The agent shows a card in the chat with the command text, a risk rating (`none` / `reversible` / `irreversible`) and an explanation of what is at stake
2. A person clicks **Run** or **Decline**; an irreversible command asks for confirmation twice
3. The command runs on the server and survives closing the tab; a running command can be stopped with **Cancel**
4. Every command on the target, with its output and result, is visible on the **Commands** tab of that target

Only one changing command runs on a target at a time.

**Long reads.** A read-only query needs no approval, whatever its length. While it takes less than 30 seconds, the agent waits for it. A longer one goes on in the background without starting over: a card with the query, its time limit and a **Cancel** button appears in the chat, the agent goes on with other work, and the result comes to the chat as a report. Such a query holds a data snapshot open, so the database cannot clean up old versions of rows that changed - on a busy table that means visible growth of the table and its indexes, and the card warns about it. The agent stops a query it no longer needs by itself. Reads of table data are available when the target has **Enable SQL Mode** turned on and the person has the right to run queries (the **operator** or **owner** role). The **Enable SQL Mode** switch itself stays greyed out until `SQL_MODE=true` is set in `.env`. The number of concurrent background reads per target and their time limit are set by the `LONG_READ_MAX_PER_TARGET` (3 by default) and `LONG_READ_TIME_LIMIT_SECS` (30 minutes by default) environment variables. When every place is taken, the query is stopped at 30 seconds and the agent is told why. `LONG_READ_DISABLED=true` turns the background off: every read then stops at 30 seconds. Queries of scheduled checks and other runs without a person never go to the background.

Background reads are listed on the **Commands** tab of the target, with who started them. A read started in somebody's private chat is listed there without its text and result; anyone who may use the target can stop it.

## Notes and project settings

The target's **Notes** tab holds shared notes. **My Notes** in the project holds your personal notes.
Select a note to read it in full and see its source. Available actions depend on your rights.
When the shared sheet is full, delete an unneeded note or ask the agent to choose one to archive. Then add the new note.

In **Settings → General**, choose the agent language and add project instructions.
The interface stays in English. The background note writer is off by default. Its settings are in the [installation guide](install-guide.md).

## Check that it works

Once everything is set up, make sure it works:

1. **Chat**: open a chat with the agent and ask about the state of the database, for example: _"Show me the current load on the database"_
2. **Monitoring**: if you configured a schedule, wait for the first run and check the result in the **Monitoring** section
3. **Target**: in the **Targets** section, make sure the target status is **Healthy**

## What the agent does besides analysis

- **PostgreSQL reference inside the installation** - the image ships with the official PostgreSQL 15-19 documentation. The agent searches it and quotes pages, answering for the version that runs on your server. If the server version is not known yet, the agent asks for it instead of answering for a different one.
- **Clusters** - Patroni and clusters built on other replication software: node roles, replica lag, settings that differ between nodes. See [targets.md](targets.md).
- **Memory per target** - the agent keeps notes about the project and its databases and searches past chats and monitoring runs for that target, so a new session does not start from a blank page.
- **Incident records and notifications** — the **Alerts** section and messages through enabled channels when a record opens and closes.
- **Commands with human approval** - when the switch is explicitly turned on (see section 7 above).
- **Working together in a chat** - several people from the project can take part in one chat; you can see who is in the chat right now.
- **Guide an investigation** by sending a clarification in the same chat while the agent works. Select **Pause** to take a break. The chat shows when the pause expires. Send a message before then to continue. After 30 minutes without a message the investigation ends.
- **The answer is produced on the server** - generation is not tied to the tab: you can close or reload the page and come back to the full answer. An answer being written right now shows on every open of the chat, from another device too. A dropped connection is restored, and what was missed is caught up from history.

## Limits

- **Changes only with human approval** - the agent never changes the database on its own: it analyses and proposes. It can propose a changing command only if the target has the **Allow changes** switch turned on, and the command runs only after a person clicks. Everything else (restarting services, editing `postgresql.conf`, actions at the OS level) is done by hand.
- **Vanilla PostgreSQL only** - the agent does not know about forks (Postgres Pro, Tantor and others). All recommendations and analysis are based on what standard PostgreSQL offers.
- **No backup strategy analysis** - the agent sees the state of WAL archiving, but it does not review backup schemes (pg_basebackup, pgBackRest, WAL-G) or judge whether they fit.
- **No built-in Telegram delivery.** Email, Mattermost and Slack are available.
- **No ticketing integration** - the agent cannot create tasks in Jira or other ticketing systems. Problems it finds have to be filed by hand.
- **Only the documentation pages shipped in the image** - PostgreSQL versions outside 15-19 and external sources (articles, extension documentation, forks) are not available to the agent.

These are product properties, meant to be that way. Bugs in the current version and the workarounds for them are tracked separately: [known-issues.md](known-issues.md). What is new in this version is in [changelog.md](changelog.md).
