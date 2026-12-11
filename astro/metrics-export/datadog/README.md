# Astro Datadog dashboards

Example Datadog dashboards for Astro Deployments:

- `datadog-dash.json`, **Astro Deployment Overview (Datadog)**: health, DAG, task, pool, and resource usage of a single Deployment, with a short task log summary.
- `datadog-task-logs-dash.json`, **Astro Task Logs (Datadog)**: task log volume, errors, and warnings, broken down by DAG, task, run, and try, with log streams.

They use the three kinds of data an Astro Deployment can send to Datadog:

| Data | How to enable | Used by |
| --- | --- | --- |
| Infrastructure metrics (`container_*`, `kube_pod_*`, `kubelet_stats_*`) | Create a **Datadog** metrics export. See [Datadog infrastructure metrics](https://www.astronomer.io/docs/astro/export-metrics#datadog-infrastructure-metrics). | Overview: pod health, CPU, memory, and ephemeral storage panels |
| Airflow metrics (`airflow.*`) | Set `DATADOG_API_KEY` on the Deployment. See [Export Airflow metrics to Datadog](https://www.astronomer.io/docs/astro/export-datadog). | Overview: DAG, task, pool, heartbeat, and trigger panels |
| Task logs | Set `ASTRO_DATADOG_TASK_LOGS_ENABLED=true` and `ASTRO_DATADOG_TASK_LOGS_TAGS=namespace:<deployment-namespace>`. See [Export task logs to Datadog](https://www.astronomer.io/docs/astro/export-datadog#export-task-logs-to-datadog). | Task Logs dashboard, Overview: **Task logs** group |

## Import

In Datadog, go to **Dashboards** > **New Dashboard**, then open the settings menu and choose **Import dashboard JSON**. Paste the contents of the JSON file.

You can also create the dashboards with the [Dashboards API](https://docs.datadoghq.com/api/latest/dashboards/#create-a-new-dashboard):

```sh
for f in datadog-dash.json datadog-task-logs-dash.json; do
  curl -X POST "https://api.${DD_SITE}/api/v1/dashboard" \
    -H "Content-Type: application/json" \
    -H "DD-API-KEY: ${DD_API_KEY}" \
    -H "DD-APPLICATION-KEY: ${DD_APP_KEY}" \
    -d @"$f"
done
```

## Template variables

- `deployment`: the Deployment's Kubernetes namespace (the `namespace` tag). Astro adds this tag to both infrastructure and Airflow metrics. Task logs need it set by hand, see below.
- `dag_id`: filters the DAG run, task duration, and task log panels.
- `task_id`, `run_id`, `try_number` (Task Logs dashboard only): filter task logs by task, DAG run, and try.

## Notes

- **Task logs need a namespace tag.** Astro tags task logs with `dag_id`, `task_id`, `run_id`, and `try_number`, but not with the Deployment namespace. To filter logs by Deployment, set `ASTRO_DATADOG_TASK_LOGS_TAGS=namespace:<deployment-namespace>` (Runtime 9.2.0+). Without this tag, the task log panels stay empty when a Deployment is selected. The worker Pod name in `host` starts with the namespace, but Datadog doesn't support a wildcard after a template variable, so the dashboards can't filter on `host:<namespace>-*`.
- **Log level and message.** On Airflow 3, task logs are structured. The log level is in the `level` attribute and the log text in the `event` attribute. The logging provider sends every line with status `info`, so the log panels match errors with `@level:error OR status:error` (Airflow 2 logs carry the right status). The log streams show `level` and `event` columns. To use them everywhere in Datadog, add a [Status Remapper](https://docs.datadoghq.com/logs/log_configuration/processors/#log-status-remapper) for `level` and a [Message Remapper](https://docs.datadoghq.com/logs/log_configuration/processors/#log-message-remapper) for `event` to a log pipeline filtered on `source:astronomer`.
- **CPU usage.** Astro sends `container_cpu_usage_seconds_total` to Datadog as count deltas with no submission interval, so `.as_rate()` doesn't convert them to a per-second rate. Each point is the CPU time used during one 60-second collection interval. The CPU panels average the points in each rollup bucket and divide by 60 to show cores (`<query>.as_count().rollup(avg)` with the formula `q1 / 60`). This holds at any dashboard time range.
- **Pod counts** show pods that are ready now (`kube_pod_status_ready`), not every pod seen during the time range. The query uses `.rollup(max)`: with the default average, a pod that becomes ready or stops within a rollup interval counts as a fraction.
- **Pool metrics** use only series tagged with `pool_name`. Airflow also sends an untagged copy of each pool metric, which would show up as `N/A`.
- **Timers are DogStatsD histograms.** Airflow timers such as `airflow.dagrun.duration.success` arrive as `.count`, `.avg`, `.median`, `.max`, and `.95percentile` series, in milliseconds. That's why the dashboard shows P95 values, while the Grafana dashboards show P90.
- **Running and queued tasks** come from pool slots (`airflow.pool.running_slots`, `airflow.pool.queued_slots`), summed over all pools. The Astro executor reports `airflow.executor.running_tasks` and `airflow.executor.queued_tasks` as 0, and `airflow.executor.open_slots` as unlimited. Pool slots count tasks only when each task uses 1 slot, which is the default.
- **Task run counts** use `airflow.ti.finish` filtered by `state`, which carries `dag_id` on Airflow 2 and 3. `airflow.ti_failures` isn't sent on Airflow 3.
- **Scheduling delay** has two metrics, both sent on Airflow 2 and 3: `airflow.dagrun.schedule_delay` (from the scheduled time until the DAG run starts) and `airflow.dagrun.first_task_scheduling_delay` (from the scheduled time until the first task starts). They're only sent for scheduled DAG runs, so the panel can stay empty for Deployments with only manual or catch-up runs.
- **Counts** of DAG runs, task runs, killed tasks, and triggers use `<query>.rollup(sum)` with the formula `q1 * 10`, not `.as_count()`. DogStatsD sends counters as per-second rates over its 10-second flush interval. Datadog sometimes treats such a metric as a gauge at query time, and then `.as_count()` returns 0.1 per event. Summing the points and multiplying by the flush interval gives the right count whatever type Datadog assigns.
- **Run count bars** are stacked. Datadog stacks bars only within one request, so each trend panel puts all its queries in one request.
- **State colors** follow the Airflow UI: succeeded green, failed red, up for retry yellow, running cyan, and queued gray. Datadog has no cyan palette, so running uses the `cool` palette.
- **DAG run counts** use the `dag_id`-tagged series (`dag_id:*`). If you also set `AIRFLOW__METRICS__STATSD_DATADOG_ENABLED=True`, Airflow sends a second tagged copy of each DAG run timer, and DAG run counts double.
- **KubernetesPodOperator and Kubernetes executor pods** are matched by their default container name, `base`. Change the `container:base` filters if your task pods use a different container name.
- Airflow 2 and Airflow 3 metric names differ in a few places. Where they do, panels query both names, for example `airflow.zombies_killed` (Airflow 2) and `airflow.task_instances_without_heartbeats_killed` (Airflow 3).
