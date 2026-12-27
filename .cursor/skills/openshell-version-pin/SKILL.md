---
name: openshell-version-pin
description: >-
  Upgrade, downgrade, or pin OpenShell CLI and cluster gateway versions so they
  match. Use when switching OpenShell versions, fixing CLI/gateway mismatch
  (Protobuf errors, missing `openshell inference`, provider profile openai not
  found), pinning 0.0.83 or 0.1.6, bumping Chart.yaml/Chart.lock, or when the
  user says subir/bajar versión OpenShell, pin openshell, or CLI vs gateway
  version conflict.
---

# OpenShell Version Pin (Upgrade / Downgrade)

Keep the **workstation CLI** and the **gateway** on compatible versions. On
`main`, the validated pair is **0.0.83** (CLI + cluster chart). Do not leave
CLI **0.1.6** pointed at gateway **0.0.83**.

**Manual guide (no skills):** [docs/openshell-installation.md § Version upgrade / downgrade](../../../docs/openshell-installation.md#version-upgrade--downgrade-cli--cluster)

## Compatibility (validated)

| CLI | Gateway | Result |
|---|---|---|
| `0.0.83` | `0.0.83` (Helm chart) | Demo `main` path works (`inference.local`, providers) |
| `0.1.6` | `0.0.83` | Breaks: Protobuf decode on profiles, missing `openshell inference`, `provider profile 'openai' not found` |
| `0.1.6` | `0.1.x` chart | Separate upgrade branch / flow (not `main` demo) |

Policy (2026-11-12): stable demo on `main` stays **0.0.83**. Upgrade to 0.1.6 is a deliberate stack change (new scripts/providers), not a casual CLI bump.

## Detect mismatch

```bash
openshell -V
# or: openshell --version
type -a openshell
openshell status   # Status + Version must match the binary you intend
```

Also check PATH order: `~/.local/bin` should win over `/opt/homebrew/bin` (Homebrew may still hold 0.1.6).

Symptoms of CLI newer than gateway `0.0.83`:

- `failed to decode Protobuf message` on `openshell profile list` / `provider list-profiles`
- `unrecognized subcommand 'inference'`
- `provider profile 'openai' not found` during `launch-openclaw`

## A. Pin / switch workstation CLI

Prefer the project installer with an explicit pin ([NVIDIA install docs](https://docs.nvidia.com/openshell/latest/about/installation)):

```bash
OPENSHELL_VERSION=0.0.83 ./scripts/install-openshell.sh
openshell -V   # expect 0.0.83
```

### Fast rollback via local backups (macOS)

If bak binaries already exist under `~/.local/bin/`:

```bash
# Example: downgrade 0.1.6 → 0.0.83
cp -f ~/.local/bin/openshell ~/.local/bin/openshell.0.1.6.bak
cp -f ~/.local/bin/openshell.0.0.83.bak ~/.local/bin/openshell
chmod +x ~/.local/bin/openshell
openshell -V
```

Keep named backups (`openshell.<version>.bak`) before every swap. Do **not** commit binaries into the repo.

### After any CLI change (cluster gateway)

```bash
make -C deploy openshell-register-gateway   # GATEWAY_NAME=ocp by default
openshell status   # Connected + Version matches pin
```

Then re-launch if sandboxes were broken:

```bash
POLICY_FILE=config/openshell/default.yaml \
INFERENCE_BACKEND=direct \
APPS_DOMAIN=$(oc get ingress.config.openshift.io cluster -o jsonpath='{.spec.domain}') \
make -C deploy launch-openclaw
```

## B. Pin / bump cluster gateway (Helm)

Source of truth: `deploy/helm/openshell/Chart.yaml` (`dependencies[].version` + `appVersion`) and committed `Chart.lock` ([ADR-0006](../../../docs/adr/0006-explicit-version-pinning.md), [ADR-0003](../../../docs/adr/0003-openshell-deployment-on-openshift.md)).

1. Edit `dependencies[].version` (and `appVersion`) to the target chart version (no leading `v`).
2. Refresh the lock and vendor the chart:

```bash
cd deploy/helm/openshell
DOCKER_CONFIG="${DOCKER_CONFIG:-$(pwd)/.docker}" mkdir -p "$DOCKER_CONFIG"
helm dependency update   # or: make -C deploy deploy-openshell (runs helm dependency build)
```

3. Redeploy:

```bash
APPS_DOMAIN=$(oc get ingress.config.openshift.io cluster -o jsonpath='{.spec.domain}') \
  make -C deploy deploy-openshell
make -C deploy validate-openshell
openshell status
```

4. Align the workstation CLI to the **same** major/minor line (section A).

### Clean redeploy when upgrade leaves bad TLS

certgen does **not** rotate an existing server cert on `helm upgrade`. If the Route SAN is wrong after a bump:

```bash
make -C deploy undeploy-openshell
APPS_DOMAIN=... make -C deploy deploy-openshell
make -C deploy deploy-openclaw-ui-proxy
```

## C. Verify

```bash
openshell -V
openshell status
make -C deploy validate-openshell
# Demo backstage:
POLICY_FILE=config/openshell/default.yaml INFERENCE_BACKEND=direct make -C deploy launch-openclaw
VERIFY_PROFILE=demo ./scripts/verify.sh
```

Expect CLI and gateway `Version` lines to agree, and `openshell inference --help` to exist on the **0.0.83** demo path.

## Safety rules

- Never mix CLI **0.1.6** with gateway chart **0.0.83** on the demo cluster.
- Prefer `OPENSHELL_VERSION=… ./scripts/install-openshell.sh` over `brew install openshell` / unpinned latest.
- Do not store real kubeconfigs or mTLS private keys in the repo; registration writes under `~/.config/openshell/` only.
- Chart bumps are deliberate commits; re-test before merging ([ADR-0006](../../../docs/adr/0006-explicit-version-pinning.md)).
- Shell with OpenShift / `openshell` / `make -C deploy …`: use unsandboxed permissions (`required_permissions: ["all"]`).

## Related

- Local install: `openshell-local-install`
- Cluster install: `openshell-cluster-install`
- Demo stack: `demo-backstage-install`
- Guide: [docs/openshell-installation.md](../../../docs/openshell-installation.md)
- Architecture: [docs/AGENT-SANDBOX-AND-OPENSHELL.md](../../../docs/AGENT-SANDBOX-AND-OPENSHELL.md)
