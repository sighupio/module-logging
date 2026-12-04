# Logging Core Module Release vTBD

Welcome to the latest release of the `logging` module of [`SIGHUP Distribution`](https://github.com/sighupio/distribution) maintained by team SIGHUP by ReeVo.

This release fixes the collection of the etcd logs from the control-plane nodes and adds an alert for records sent to the errors output.

## New Features ✨

- [[#243](https://github.com/sighupio/module-logging/pull/243)] `LoggingRecordsToErrorOutput`: fluentd sent records to the `errors` output (MinIO bucket `errors`), for example after an OpenSearch mapping conflict or a line that a parser filter cannot parse. Records rejected by OpenSearch are not in the log storage. The bucket deletes them after 7 days.

## Bug Fixes 🐞

- [[#240](https://github.com/sighupio/module-logging/pull/240)] etcd logs are now collected. Before, the `systemd-etcd` Flow selected no pod and the logs were dropped.
