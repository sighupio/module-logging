# Logging Core Module Release vTBD

Welcome to the latest release of the `logging` module of [`SIGHUP Distribution`](https://github.com/sighupio/distribution) maintained by team SIGHUP by ReeVo.

This release fixes the collection of the etcd logs from the control-plane nodes and adds alerts for log loss that raises no error.

## New Features ✨

- [[#241](https://github.com/sighupio/module-logging/pull/241)] New alerts for log loss that raises no error:
  - `LoggingFlowSilent`: the systemd-etcd, systemd-common or audit flow received nothing for 1 hour.
  - `LoggingLokiNotReceiving`: fluentd writes to Loki but Loki receives nothing.
  - `LoggingLokiDiscarding`: Loki discards lines that fluentd will not retry.
  - `LoggingLokiFlushFailures`: a Loki ingester cannot write chunks to the object storage.

## Bug Fixes 🐞

- [[#240](https://github.com/sighupio/module-logging/pull/240)] etcd logs are now collected. Before, the `systemd-etcd` Flow selected no pod and the logs were dropped.
