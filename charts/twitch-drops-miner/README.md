# Twitch Drops Miner

[Twitch Drops Miner](https://github.com/rangermix/TwitchDropsMiner) on Kubernetes.

See [values.yaml](values.yaml) for all options.

## Install from GHCR

<!-- x-release-please-start-version -->
```bash
helm install twitch-drops-miner oci://ghcr.io/tobiasgoetz/helm-charts/twitch-drops-miner --version 2.0.1 \
  -n twitch-drops-miner --create-namespace \
  -f values.yaml
```
<!-- x-release-please-end -->
