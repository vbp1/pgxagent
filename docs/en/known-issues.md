# Known issues

This page collects what you can run into in the current version of XAgent, and what to do about it. The list grows as issues are found and is updated with every release.

## Metrics and logs



### Metric search sees only the families that have a rule of their own

A metric query takes the rule with the longest matching prefix and, if none matches, the base node template. Metric search by name is built from the rules only: metrics labelled by the base template alone are not found, although they can be queried by name. The built-in **Spectrum** preset holds only the `node_` rule, so on a target with that preset the search does not find `spectrum_*` metrics.

**What to do:** ask the agent to show metric groups and open a group. The overview also discovers names under the base node template. For ordinary substring search, add a rule for each family. For Spectrum and Vision, that is the rule `spectrum_` → `node_name="{{hostname}}"`.

## Scheduled monitoring

### Editing a cron expression during a check may leave the next run unchanged

If you edit the cron expression while a check is running, the next check may still follow the previous schedule. Changing the automatic interval limits recalculates the next run immediately.

**What to do:** edit the cron expression between checks. If you edited it during a check, wait for the check to finish and review the next run time. If it is wrong, save the schedule again.

### Deleting a schedule can fail without a message

If the service refuses to delete a schedule, the settings screen stays as it was, with the delete confirmation still open, and says nothing about the refusal.

**What to do:** if pressing delete does not take you back to the list of schedules, reload the page, check whether the schedule is still there, and look at `docker compose logs xagent-core` for the reason.

### A long run is ended before it finishes

`TIMEOUT_FOR_RUNNING_SCHEDULE_SECS` (900 seconds by default) is how long a run is given before it is taken for dead. A run that reaches the limit is ended, recorded as a failed run and counted towards the schedule's failure streak, so a heavy playbook on a large database can keep failing without ever writing a report.

**What to do:** for heavy playbooks, raise `TIMEOUT_FOR_RUNNING_SCHEDULE_SECS` to the time they actually need. The lowest value the service accepts is 60 seconds.

### A time range that cannot be parsed is replaced with the default

If a schedule is created through the API, the analysis time range is not validated: a value in a format that cannot be parsed is silently replaced with the playbook default (usually `1h`), and the report says nothing about the substitution. In the interface the **Time Range** field is a dropdown, so an unparseable value cannot be entered by hand.

**What to do:** when you create a schedule through the API, write the range the same way the interface lists it (`15m`, `1h`, `6h`, `24h`, `7d`, `30d`), or as a full date such as `2026-08-27T10:00:00Z`. If a check covered a different period than the one you set, check how the range is spelled.

## Interface

### When the connection drops, the menu counters silently show stale numbers

The number badges next to the **Alerts** item keep showing the last value they read, with nothing to say the update failed. The **Alerts** page itself does warn about it with a red line; the menu does not.

**What to do:** if the numbers look suspiciously frozen, open the **Alerts** page and see whether it warns about a failed update.

### The target creation window locks when the check after creation fails

Adding a standalone database takes three steps in one window: create the record, check the connection, collect facts about the database. If the service does not answer the connection check (for example, the network dropped or the session expired), the window stays in its busy state and cannot be closed. The database record is already created at that point.

**What to do:** reload the page. The new database is in the **Targets** list with its connection status.
