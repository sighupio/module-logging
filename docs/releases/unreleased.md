# Logging Core Module Release vTBD

Welcome to the latest release of the `logging` module of [`SIGHUP Distribution`](https://github.com/sighupio/distribution) maintained by team SIGHUP by ReeVo.

This release fixes the collection of the etcd logs from the control-plane nodes.

## Bug Fixes 🐞

- [[#240](https://github.com/sighupio/module-logging/pull/240)] etcd logs are now collected. Before, the `systemd-etcd` Flow selected no pod and the logs were dropped.
