# Contributing to the Trust Anchor chart

Contributions are welcome. This repository holds a single Helm chart, `charts/trust-anchor`.

## Pull requests

- Open a pull request against `main`.
- Apply exactly one **semver label** — `patch`, `minor` or `major`. The CI (`chart-pr.yml`) requires
  it and bumps `charts/trust-anchor/Chart.yaml` accordingly; a merge to `main` then publishes the
  chart to `oci://quay.io/fiware/helm-charts/trust-anchor`.
- Keep the values documented with the `# --` helm-docs annotations; the README values table is
  regenerated on release.

## Before pushing

Run locally, from the repository root:

```bash
helm repo add fiware https://fiware.github.io/helm-charts
helm repo add postgres-operator https://opensource.zalando.com/postgres-operator/charts/postgres-operator
helm dependency update charts/trust-anchor
helm lint charts/trust-anchor
helm unittest charts/trust-anchor
helm template trust-anchor charts/trust-anchor -f charts/trust-anchor/examples/trust-anchor.yaml
```

The end-to-end integration scenarios (reference, consent, eventing, eidas) that exercise the trust
anchor together with a provider and a consumer live in the
[data-space-connector](https://github.com/FIWARE/data-space-connector) umbrella, which consumes this
chart as a published OCI artifact.
