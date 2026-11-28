# metallb

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

MetalLB plus its IPAddressPool and L2Advertisement resources

**Homepage:** <https://github.com/Gilk260/helm-metallb>

## Usage

Consumed from git by tag (no Helm repository). Argo CD source:

```yaml
repoURL: https://github.com/Gilk260/helm-metallb
path: .
targetRevision: v0.1.0
```

MetalLB values go under `metallb:`.

## Ordering

The IPAddressPool and L2Advertisement objects need the MetalLB CRDs and a ready controller
(their admission webhook is served by the controller). Both ship in this release: Argo CD
applies the CRDs first and skips the dry run of resources whose CRD is part of the same sync,
and the pools carry `argocd.argoproj.io/sync-wave: "1"` so they are applied only once the
wave 0 resources (controller Deployment included) are healthy. Outside Argo CD the annotation
is inert: rerun the release if the webhook was not ready yet.

## Bumping MetalLB

Change the dependency version in `Chart.yaml`, run `helm dependency update .`, commit `Chart.lock`,
bump the chart `version`, and tag `v<version>` after merge. Read the MetalLB release notes first:
https://metallb.universe.tf/release-notes/

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Gilk | <Gilk260@gmail.com> |  |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://metallb.github.io/metallb | metallb | 0.16.2 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| ipAddressPools | object | `{}` | IPAddressPools to create, as a map of pool name to options. `addresses` (list of CIDRs or ranges, required), `autoAssign` (default true), `avoidBuggyIPs` (default false), `l2Advertisement` (default true: also creates an L2Advertisement for this pool). |
| metallb | object | `{}` | Values passed to the metallb dependency. See the upstream chart. |

## License

Apache License 2.0. See [LICENSE](LICENSE).
