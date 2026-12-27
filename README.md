# di-framework-kube

`di-framework-kube` is a single distributable CLI that creates an isolated
[Kubesolo](https://github.com/portainer/kubesolo) cluster and installs the
[wasmCloud runtime operator](https://wasmcloud.com/docs/kubernetes-operator/).
Kubesolo creation and deletion stay in this CLI. Everything installed inside the
cluster (wasmCloud, tenancy, admission, routing) comes from the published
`@di-framework/platform` package, which `up` applies through Pulumi.

Node.js, npm, and Pulumi are required for provisioning. The binary retains a Helm
client for status and legacy cleanup, so `helm` is not required. It downloads
the pinned official `kubesoloctl` executable on first use, verifies its SHA-256
digest, and caches it. Kubesolo and wasmCloud container images are still pulled
from their upstream registries.

Pinned platform versions:

- Kubesolo `v1.2.0` (Kubernetes `v1.35.7+kubesolo-v1.2.0`)
- wasmCloud runtime operator `2.8.0`

## Quick start

Container mode supports macOS and Linux on amd64 and arm64. It requires a
running Docker Engine. The first invocation downloads images and can take a few
minutes.

```sh
di-framework-kube up
di-framework-kube status
di-framework-kube outputs
```

The default instance is named `local`. Its Kubernetes API and credentials are
kept in a dedicated kubeconfig rather than read from the current `kubectl`
context, and `up` prints its path. `up` and `down` never write to
`~/.kube/config`: every Kubesolo instance names its admin user
`kubernetes-admin`, so merging one instance there would replace another's
credentials. Use `di-framework-kube kubeconfig --name <instance>` instead. Workload HTTP is published only on `127.0.0.1:28080` and reaches the
default wasmCloud host group through NodePort `30080`.

`outputs` prints the connection contract for other tooling:

```json
{
  "kubeconfig": "/path/to/di-framework-kube/local/kubeconfig",
  "namespace": "wasmcloud",
  "endpoints": {
    "http": "http://127.0.0.1:28080",
    "kubernetes": "https://127.0.0.1:54321"
  }
}
```

Deploy a workload with the kubeconfig returned by `di-framework-kube
kubeconfig`. HTTP workloads are routed by their configured `Host` value:

```sh
export KUBECONFIG="$(di-framework-kube kubeconfig)"
kubectl -n wasmcloud apply -f workload.yaml
curl -H 'Host: my-application' http://127.0.0.1:28080/
```

Re-running `up` upgrades the existing Helm release in place. Remove wasmCloud
while preserving Kubesolo:

```sh
di-framework-kube down
```

Permanently remove the managed cluster and its data volume:

```sh
di-framework-kube down --purge-cluster
```

`--purge-cluster` is destructive. It is refused for clusters supplied with
`--kubeconfig`.

## Example applications

Six additional [main verification apps](examples-apps/FEATURES.md) exercise the
service bindings, static assets, actors, cron, queues, and migrations against
local Bun and the real Kubernetes API.


The [examples-apps workspace](examples-apps/README.md) contains a greeter, product
catalog, quote API, seven service-binding examples, and five Node compatibility probes for DI Framework 6.
Install dependencies and deploy all examples to this platform:

```sh
cd examples-apps
bun run link:framework
bun run deploy
bun run smoke
```

The workspace includes a local component registry, deployment configuration, and
API checks that run both locally and against the deployed Wasm components.

The examples link core, HTTP, the CLI, CLI extension, platform bindings, and the
platform plugin to the sibling `di-framework`, `cli-extensions`, and `platform`
checkouts. Build those checkouts first. Deployment
builds and imports a pinned wasmCloud 2.8.0 host with its opt-in `wasi-tls`
feature; see the example README for requirements and verification results.
The probes exercise runtime APIs, crypto reference vectors, and HTTP/TCP/UDP over
WASI sockets, using a cluster-local echo service and an explicit DNS allowlist.
See the [published 5.2.12 baseline](examples-apps/verification-5.2.12.md) and
[local verification report](examples-apps/verification-local.md).
The wasmCloud chart stays `2.8.0`; the PostgreSQL example provisions its database and configures the native host plugin.

## Existing clusters and Linux service mode

Install onto an explicitly selected existing cluster:

```sh
di-framework-kube up \
  --name edge \
  --kubeconfig /secure/path/admin.kubeconfig \
  --context edge-admin
```

Run Kubesolo as a native Linux service instead of a container:

```sh
sudo di-framework-kube up --name edge --run-mode service
```

Kubesolo host mode has privileged OS requirements and conflicts with an active
host container runtime. Review the upstream Kubesolo installation guide before
using service mode.

## Configuration

Useful `up` flags include:

| Flag | Default | Purpose |
| --- | --- | --- |
| `--name` | `local` | Isolated instance and state name |
| `--run-mode` | `container` | Kubesolo `container` or `service` mode |
| `--http-port` | `28080` | Loopback workload port in container mode |
| `--node-port` | `30080` | wasmCloud host NodePort; `0` uses ClusterIP |
| `--namespace` | `wasmcloud` | Platform namespace |
| `--chart-version` | `2.8.0` | Pinned runtime-operator chart |
| `--values`, `-f` | none | Additional Helm values file; repeatable |
| `--allow-insecure-registries` | false | Permit plain-HTTP component registries |
| `--insecure-registry` | none | Plain-HTTP registry `host[:port]` tenant hosts may pull from; repeatable, kept by later `up`s, needs `--allow-insecure-registries` |

Values files are merged after the Kubesolo profile, so they can override host
resources, plugins, NATS settings, or any other runtime-operator chart value.
The built-in profile disables the deprecated runtime gateway, creates one
HTTP-enabled host, and applies the memory sizing used by DI Framework's
JavaScript components.

The insecure-registry switch changes all registry connections of the shared
wasmCloud host; use it only for a trusted local development registry. From
`@di-framework/platform` 6.0.11 on, tenant hosts never get that blanket switch: with the
switch set, they may pull over plain HTTP only from the exact `host[:port]` entries in the
platform config's `insecureRegistries`, which `--insecure-registry` adds to. (The platform also
allowlists its own registry when a program installs it; the program this CLI generates does not.)

## Build and release

Go 1.26 or newer is required to build from source.

```sh
make test
make build
./bin/di-framework-kube version
```

Tagged releases are built as static Linux and macOS binaries for amd64 and
arm64. `kubectl` was used by the acceptance test and examples, but neither
`kubectl` nor `helm` is required for `up`, `status`, `outputs`, or `down`.

Air-gapped operation is not implemented yet: the CLI binary is self-contained,
but its pinned Kubesolo manager, Kubesolo image, wasmCloud chart, and workload
images currently come from upstream registries.

## License

Licensed under either the MIT License or Apache License 2.0, at your option.

## Shared Pulumi platform

After the cluster is reachable, `up` writes a small Pulumi project that runs the
`@di-framework/platform/existing` entrypoint against it. That package installs:

- the wasmCloud runtime operator, with `allowSharedHosts=false` (administrator Helm
  values cannot turn it back on), plus the default host group and the HTTP entrypoint;
- the `Tenant` and `User` CRDs and the tenants and users you declare;
- per tenant: a namespace, a dedicated `hostgroup-<tenant>` wash host in its runtime
  namespace, quotas, network policy, and a `di-user-<name>` service account per member;
- the validating admission policies that keep tenant workloads in their own
  environment and limit them to approved host interfaces, bindings, and volumes;
- the tenancy controller, which reconciles backing services and bindings, publishes
  console log projections, and mounts platform-managed workload storage.

A fresh managed instance with one tenant takes 8–9 minutes to come up on a
laptop, most of it image pulls and the first tenant host rollout.

Install Node.js, npm, and the Pulumi CLI before running `up`. By default the CLI
installs the pinned `@di-framework/platform@6.0.31` from npm:

```sh
di-framework-kube up
```

Select another published version with `--platform-package`:

```sh
di-framework-kube up --platform-package @di-framework/platform@6.0.28
```

A release before 6.0.29 does not list the tenant host image this CLI pins, so `up` pins
the newest CLI default that release does list instead (`...@sha256:8f0ee9c5...` from
6.0.20 to 6.0.28, as described with `tenantHostImage` below).

The pin moves with this CLI's releases (`DefaultPlatformPackage` in
`internal/platform/pulumi.go`). Use an exact version; ranges are rejected.
Moving the pin upgrades existing instances on their next `up`; read
[Upgrading an existing instance](#upgrading-an-existing-instance) first.

Use `--platform-config /absolute/path/platform.json` for tenant declarations:

```json
{
  "tenants": [{ "name": "alpha" }],
  "users": [{ "name": "alice", "memberships": [{ "tenant": "alpha", "role": "developer" }] }]
}
```

Updates without this flag preserve existing tenant/user declarations. Supplying
it replaces those declarations. Unless the file sets `tenantHostImage`, `up` pins
the tenant host to
`ghcr.io/di-framework/wash:2.8.0-wasi-tls@sha256:bbe9587c508079074d43f4c27c53eadd92ed2825dc3541b7bcbc1f79a4e843a0`,
the platform's own default at 6.0.31 (unchanged since 6.0.29): wash 2.8.0 with wasi-tls, patch 0002
(`--insecure-registry`) and patch 0003 (NATS blobstore credentials, which a tenant registry
set through `tenantAuth.registry` needs for its own NATS account). For exclusive instances,
set `tenantHostImage` to the platform's matching `wasi-tls-exclusive` build,
`ghcr.io/di-framework/wash:2.8.0-wasi-tls-exclusive@sha256:fb1d4bd2d4cd2e3a9fd6b611121bdac26d1b5ca95896e5a4acfbb35439dc0465`
at 6.0.31; these two are the current images the platform lists for patch 0003 (it also
still lists the 6.0.28 pair, `8f0ee9c5` and `6fea0163`), and a tenant registry stays
anonymous on any other. A `tenantHostImage` equal to an earlier CLI default
(`...@sha256:ee89fd4b...`, before patch 0002, `...@sha256:d88158b0...`, before patch 0003,
or `...@sha256:8f0ee9c5...`, the 6.0.28 default) is replaced by the current default on the
next `up`, whether it was saved by an earlier `up` or set in `platform.json`, and `up`
prints a one-line notice naming both images. With a `--platform-package` release that does
not list the current default, `up` instead uses the newest CLI default that release lists
(`...@sha256:8f0ee9c5...` from 6.0.20 to 6.0.28), for an unset, saved or earlier-default
image alike, and the notice names the image chosen. Before 6.0.20 no release lists a CLI
default host image (6.0.15-6.0.19 give a tenant registry its own NATS account only on
other wash builds, set with `tenantHostImage`; before 6.0.15 there is no registry
account): an unset image gets the current default and an earlier default is kept, and
`up` prints a notice on every run that the registry stays anonymous on that image (for an
earlier default, naming which releases list it) until `tenantHostImage` names an image the
release lists. A `file:` tarball, whose version is unknown, may not list the current
default; an unset image gets it without a notice and an earlier default is kept with the
same repeating notice. To keep an
earlier build on purpose with a release that would replace it, reference it in a form the
CLI does not match, for
example `ghcr.io/di-framework/wash@sha256:d88158b0b09edd9fc3e79d787762697c60f65baf134d895529e85d6c47cd80ad`
(the `ee89fd4b` build predates patch 0002, so platform 6.0.11 and later refuse it with
`insecureRegistries`).
The file also accepts `tenantHostImagePullPolicy`, `storageRoot`, `networkPolicyEngine` (`existing` or `kube-router`),
and `egressAllowedDestinations`, the `host:port` / `*.suffix:port` entries the platform's
`egress-public` class approves for tenant egress (default `[]`, which approves nothing).
Two object-valued keys pass through to the stack config unchanged, as JSON objects the
platform reads with `config.getObject`:

- `routeAliases`: administrator gateway route aliases, route name to route name, for example
  `{"identity.identity": "identity.identity-pg"}`. `up` checks only the shape: an object
  whose keys and values are non-empty strings without whitespace. It checks values from the file
  before it writes anything, and values kept from a previous `up` or set by hand (not as a
  secret) before it writes the stack config. Route grammar, reserved names and alias chains are
  checked by the platform during `pulumi up`. Removing an alias from the file and running `up`
  again removes it from the stack.
- `tenantAuth`: the tenant auth controller and registry settings the platform package documents.

Three more keys pass through unchanged:

- `insecureRegistries`: plain-HTTP registries tenant hosts may pull from, as a JSON array of
  `host[:port]` strings spelled exactly as workload references spell them, for example
  `["examples-registry.wasmcloud.svc.cluster.local:5000"]`. The platform requires
  `--allow-insecure-registries` with a non-empty list, so pass that flag on every `up`; `up`
  refuses the combination early. `--insecure-registry <host[:port]>` (repeatable) adds an
  entry to this list without a `platform.json`, so the declarations stay as they are; the
  entry is saved with the list and kept by later `up`s until a `platform.json` without it is
  passed. The examples' `bun run deploy` passes
  `examples-registry.wasmcloud.svc.cluster.local:5000` this way, so tenant workloads can pull
  from the examples registry. `up` checks only the shape (non-empty strings, no whitespace,
  no scheme or path), also for a list kept from a previous `up` or set by hand with
  `pulumi config set --path 'insecureRegistries[0]' <host>`. The exact `host[:port]` grammar is
  checked by the platform during `pulumi up`. The platform also refuses a non-empty list with a
  tenant host image built before wash patch 0002 (6.0.11 and later). This CLI's default
  `tenantHostImage` is a patch-0002 build; if you set your own, `up` prints a warning when it
  ends in a digest the platform refuses, but does not refuse it, since older platform packages
  ignore `insecureRegistries`.
- `backingServiceClasses` (a JSON array of class objects) and `seedDefaultBackingClasses`
  (a boolean): the platform's backing service class overrides and default seeding. The platform
  validates their contents.
Managed Kubesolo defaults to the shared package's policy-only kube-router
controller; external clusters default to their existing policy engine. `--values` still accepts administrator Helm values;
shared-host and watched-namespace security settings cannot be overridden.

Each instance stores its Pulumi project under `<state-dir>/<name>/platform`, with
stack `dev`, a local file backend, and a mode-0600 `.passphrase` file. Back up this
whole directory. Do not create another stack for the same cluster. A cluster-level
ownership claim rejects competing installations and is released only after a
successful `down`. `down --purge-cluster` destroys the platform before deleting
Kubesolo and its data. Failed updates keep their project and connection state so
`up` can retry and `down` can clean up.

To inspect or operate the same project directly, change into that directory and
set `PULUMI_CONFIG_PASSPHRASE` from `.passphrase` without printing it, then use
`pulumi preview --stack dev` or `pulumi up --stack dev`. The project records its
backend URL. Do not run direct Pulumi commands and this CLI concurrently. Use the existing
cluster deployment target in the framework CLI, with this instance's kubeconfig
and your application registry. Cluster creation/deletion remains owned by this CLI.

### Upgrading an existing instance

On an instance created by an earlier CLI release, a plain `up` with this release:

1. **Upgrades the platform package** from the old pin (`@di-framework/platform@6.0.2` in
   v0.0.4 and earlier, `6.0.13` in v0.0.5) to `@di-framework/platform@6.0.31`. Read the
   platform package's own upgrade notes for the releases in between; a tenant registry set
   through `tenantAuth.registry` moves to its own NATS account on the way.
2. **Rolls every tenant host onto the new default image** (`...@sha256:bbe9587c...`), whether
   the instance ran the platform's previous default or an earlier CLI default
   (`...@sha256:ee89fd4b...`, `...@sha256:d88158b0...` or `...@sha256:8f0ee9c5...`). This
   restarts all tenant workloads.
3. **With `--allow-insecure-registries`, ends the tenant hosts' blanket plain-HTTP pulls.** Since
   platform 6.0.11, tenant hosts get only the exact `host[:port]` entries in `insecureRegistries`.
   A workload that pulls from a plain-HTTP registry, such as
   `examples-registry.wasmcloud.svc.cluster.local:5000`, cannot re-pull after the restart in (2)
   unless `insecureRegistries` lists that registry.

An instance already on `@di-framework/platform@6.0.29` (this CLI's `main` before the 6.0.31
pin) only moves the package: 6.0.31 keeps the same default tenant host image
(`...@sha256:bbe9587c...`) and the same platform config keys, so `up` neither replaces
`tenantHostImage` nor needs a changed `platform.json`.

**PGlite data is not migrated by `up`.** The platform package does not bundle the embedded
PostgreSQL engine; a workload composes `@di-framework/pglite-component` itself. From 6.0.31
that provider bundles PostgreSQL 18.6 (17.11 before), opens only major version 18 data
directories, and enables `data_checksums` on clusters it creates. A workload rebuilt on
the 6.0.31 provider fails to open a PostgreSQL 17 data directory with `open-failed` until
the directory is exported and imported with the platform repository's
`platform/pglite-component/scripts/migrate-17-to-18.ts` (see "Migrating from PostgreSQL 17
to 18" in that package's README). Back up the mount first, and keep the workload on its
current provider until then; upgrading the platform alone leaves existing workloads and
their data directories as they are.

Before upgrading:

- **Check every workload's registry host.** List the component references your tenant workloads
  use and note each plain-HTTP registry, spelled exactly as the references spell it.
- **Carry those registries:** put them in `insecureRegistries` in `platform.json`, keep a
  hand-set list, or add each with `--insecure-registry`, and pass
  `--allow-insecure-registries` on the upgrade and every later `up`.
- **To defer the upgrade,** pin the package the instance runs today with
  `--platform-package @di-framework/platform@<version>` and set `tenantHostImage` to the image
  it runs today, in a form the CLI does not replace (see the note on earlier defaults
  above). Both pins stay until you drop them.

### Existing installations

An existing Helm-only installation is not silently imported or replaced. `up`
refuses it and leaves it intact. Existing state still supports Helm `status` and
`down`. Back up workload/backend data and arrange application downtime before
explicitly removing the legacy release with `down`; a subsequent `up` creates
the shared platform. Automated resource/data import is not provided. Retained
tenant data is not a backup, and purging the cluster removes it.

The shared tenant storage profile currently uses single-node host paths under
`/var/lib/kubesolo`; it is intended for local Kubesolo clusters. External clusters
must provide suitable storage/network-policy enforcement before using tenancy.
The policy-only kube-router profile preserves Kubesolo's CNI and service proxy;
it requires node privileges and uses the pinned v2.10.0 image. See the upstream
[selective functionality documentation](https://www.kube-router.io/docs/user-guide/).

### Developing the shared package locally

Use a tarball only when testing unpublished changes to `@di-framework/platform`:

```sh
# In the platform package directory:
bun run build
npm pack --pack-destination /tmp

# In di-framework-kube:
go run ./cmd/di-framework-kube up --name shared-test \
  --http-port 28089 \
  --platform-package file:/tmp/di-framework-platform-6.0.31.tgz
```

Use the filename produced by `npm pack` if the package version differs. `up` copies
the tarball into the project as `vendor/platform-<sha256>.tgz` and depends on that
copy, so rebuilding the tarball at the same path and version and rerunning `up`
installs the new build. To check which build is installed, compare
`shasum -a 256 /tmp/di-framework-platform-6.0.31.tgz` with the `vendor/` file name
under `<state-dir>/<name>/platform`.

### Known limitations

- With the platform release pinned here, the published HTTP port
  (`127.0.0.1:28080` by default) reaches only the default host group, and the
  tenant's own `di-http` Service in its runtime namespace is the only HTTP route
  into a tenant's workloads
  ([#2](https://github.com/di-framework/kube/issues/2)). Use a port-forward to it:

  ```sh
  KUBECONFIG="$(di-framework-kube kubeconfig --name <instance>)" \
    kubectl -n di-runtime-<tenant> port-forward svc/di-http 28190:80
  ```

  The platform HTTP gateway
  ([di-framework/platform#19](https://github.com/di-framework/platform/pull/19))
  removes the port-forward. Once a platform release with it is installed
  (`--platform-package`), tenant workloads are reachable at
  `http://<route-host>.<tenant>.localhost:<http-port>/`, for example
  `http://mesh-site.meshtastic.localhost:28080/`. Browsers and curl resolve
  `*.localhost` to loopback. That release also exports `routeUrlPattern`
  (`http://{host}.{tenant}.localhost:<http-port>`). The wrapper program does not
  re-export it yet, because the pinned release does not provide it.
