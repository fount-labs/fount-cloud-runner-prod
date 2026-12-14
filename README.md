# fount-cloud-runner-prod

The Tinfoil config for Fount Cloud's production runner enclaves: the pool runner `runner-pool`
and the team runners `runner-prod-tm-<24 hex>`. Each release here is measured and attested by
Tinfoil; the production coordinator ([fount-cloud](https://github.com/fount-labs/fount-cloud))
sends a job, and its credentials, only to an enclave whose attestation names a release of this
repository (its `FOUNT_RUNNER_REPO`). Prod fount-infra's team-runner Lambda creates team runners
from this repo (`teamRunnerRepo`, `teamRunnerTag`), and its Tinfoil admin key is scoped to it.

`fount-labs/fount-cloud-runner` stays the test runner: it pins the test coordinator
(`coordinator-a`) and runs the dev broker against the dev proxy.

**Draft.** Every value not known yet is a `TODO(G)`, and the release check refuses a tag while
any is left. The runbook is fount `docs/features/fount-fleet/g-production-runbook.md`, step 9.6.

The enclave runs two images, built from [fount-broker](https://github.com/fount-labs/fount-broker)
by its release workflow and pinned by digest in `tinfoil-config.yml`:

- **broker**: `fount-broker runner`, the **release** build. It dials the coordinator for jobs
  over an attested link, holds each job's credentials and relays the rest to the supervisor. Its
  proxy is compiled in (`https://proxy.fount.sh/proxy/`, fount-broker v0.9.2+, pinned at v0.11.0); the dev build's `FOUNT_BROKER_PROXY` and
  `FOUNT_BROKER_FOUNT_API` aren't read by it, so they aren't set.
- **supervisor**: `fount-supervisor serve`. It runs each job in gVisor, in the harness image
  pinned by the same config.

## Against the test runner

| Setting | Test (`fount-cloud-runner` v0.6.4, `3776717`) | Here | Why |
|---|---|---|---|
| Broker image | `broker-dev` v0.10.0 | `broker` (release build) v0.11.0 `sha256:aef1497f…` | A dev build reads endpoint overrides from the environment; a production runner must not. Same tag as the coordinator. |
| Supervisor image | v0.10.0 | v0.11.0 `sha256:0eab2e74…` | Same release as the broker. |
| `FOUNT_COORDINATOR_REPO` | `fount-labs/fount-cloud-coordinator` | `fount-labs/fount-cloud` | The prod coordinator's config repo. |
| `--coordinator` | `https://coordinator-a…` | `https://coordinator.fount.containers.tinfoil.dev` | The prod coordinator's origin. |
| `--coordinator-min-tag` | not set | `v0.1.0` | The oldest `fount-cloud` release the coordinator may run, so a rolled-back coordinator gets no jobs. |
| Allowlist: coordinator | `coordinator-a…` | `coordinator.fount.containers.tinfoil.dev` | It must resolve at deploy, so the coordinator runs first. |
| Allowlist: proxy | `dev-api.fount.sh` | `proxy.fount.sh` | The release broker's compiled-in runner host: prod fount-infra's proxy NLB (`-c proxyNlbDomain=proxy.fount.sh`) on Elastic IPs, so the allowlist's IP snapshot holds. Its A records must exist before this deploys. |
| `FOUNT_BROKER_PROXY`, `FOUNT_BROKER_FOUNT_API` | `https://dev-api.fount.sh` | **dropped** | Read only by the dev build (`internal/policy/endpoints_dev.go`). |
| `FOUNT_RUNNER_NAME` | declared bare | declared bare | Filled per container by `--variable`; `runner-prod-tm-<24 hex>` binds a team, anything else is the pool. |
| `FOUNT_HARNESS_IMAGE`, supervisor `--image` | fount-app `3b9e3ded` | fount-app `ca955ca4` | Launch took 3b9e3ded, the harness the dev end-to-end runs passed on; ca955ca4 passed the runner-image smoke test (dev stack stopped, no end-to-end). A newer one is a runner release. Both must be the same digest. |
| Secret `FOUNT_BROKER_REGISTRY_TOKEN` | yes | kept | Read-only token for the private harness. |
| Tinfoil router, websearch, ghcr.io hosts | yes | same | Inference and the harness pull. |
| `cvm-version`, shim | | same | |
| `cpus: 4`, `memory: 16384`, `--max-jobs 8 --cpus 2 --memory-mib 1536` | | 4 cores / 16 GB, not the test runner's 8 / 32 | 8 jobs at once at 1.5 GiB each fit the 12 GiB left after ~4 GB fixed (fount `m4-cloud-runners.md` §5.2: 8 PDF jobs ran under 7 GB together). The coordinator's `--slots 8` matches. |

## Secrets

One: `FOUNT_BROKER_REGISTRY_TOKEN`, a read-only GHCR token for `ghcr.io/fount-labs/fount-runner`.
If the test runner's is an organization secret, this repo gets the same one, and Tinfoil won't
take a repository secret of the same name. That's acceptable for a read-only pull token; move it
to repository scope if prod should have its own.

## Releasing

Pin the digests on `main`, then an org admin pushes a `v*` tag; **Tinfoil Release** checks the
tag is on `main` and no `PLACEHOLDER` or `TODO(G)` is left, measures, attests and publishes it,
and marks it latest so Tinfoil witnesses it. Only org admins can create `v*` tags, and none can be
moved or deleted (`docs/RULESETS.md`). The coordinator sends jobs to any release here, so the tag
push is the approval.

Then create the pool runner (`tinfoil container create runner-pool --repo
fount-labs/fount-cloud-runner-prod --tag vX.Y.Z`, with `--variable FOUNT_RUNNER_NAME=runner-pool` or none: both are the pool) and redeploy prod fount-infra with
`-c teamRunnerTag=vX.Y.Z -c teamRunnerRepo=fount-labs/fount-cloud-runner-prod`.
