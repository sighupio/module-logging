# Logging Operated Maintenance Guide

This folder contains tailor-made files to deploy the Fluentd and Fluent-bit stack via Logging operator CRDs.

Container Images for Fluentd and Fluent-bit compatibility with logging-operator can be found in the description of the [logging-operator release](https://github.com/kube-logging/logging-operator/releases).

The images in [`fluentd-fluentbit.yml`] and in all the `HostTailer` configs under [`configs`](../configs) are updated automatically by the `upgrade` task:

```bash
mise run upgrade <fluentd_version> <config_reloader_version> <fluent_bit_version>
```

**NOTE:** these image versions MUST be kept in sync with the chart version used in [`logging-operator`](../logging-operator/MAINTENANCE.md).

## Version 6.8.0 Compatible Images

For logging-operator v6.8.0, use the following compatible versions:
- **Fluentd**: `6.8.0-full` (registry.sighup.io/fury/banzaicloud/fluentd:6.8.0-full)
- **Fluent-bit**: `5.1.0` (registry.sighup.io/fury/fluent/fluent-bit:5.1.0)
- **Config-reloader**: `6.8.0` (registry.sighup.io/fury/banzaicloud/config-reloader:6.8.0)

## Grafana Dashboard

The included Grafana dashboard has been taken from: <https://raw.githubusercontent.com/kube-logging/logging-operator/master/config/dashboards/logging-dashboard.json>

## Alerts

The Logging operator creates the default fluentd alerts (`prometheusRules: true` in [`fluentd-fluentbit.yml`](fluentd-fluentbit.yml)).

[`prometheusrules.yaml`](prometheusrules.yaml) adds `LoggingRecordsToErrorOutput` for a case those alerts miss: a record that OpenSearch rejects (for example a mapping conflict) raises no error, so `fluentd_output_status_num_errors` does not move and `FluentdOutputError` stays quiet. fluentd sends the record, like records rejected by a parser filter, to the [`errors`](errors-cluster-output.yml) ClusterOutput instead.

The rule matches `plugin_id="main-fluentd-error"`, the id the operator gives to the `errorOutputRef` output. If an operator upgrade changes that id, update the rule.
