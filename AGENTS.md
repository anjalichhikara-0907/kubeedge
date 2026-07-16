# AGENTS.md

## Cursor Cloud specific instructions

KubeEdge is a Go monorepo (Go workspace, see `go.work`) that extends Kubernetes to the edge.
Main components: `cloudcore` (cloud side: CloudHub + EdgeController + DeviceController),
`edgecore` (edge side: EdgeHub, edged, MetaManager, DeviceTwin, EventBus), and the `keadm`
installer. Build/test/lint targets live in the root `Makefile` (`make all|test|lint|verify|e2e`);
build logic is in `hack/`.

### Environment facts (already true on the VM)
- Go **1.23.12** is auto-selected via `GOTOOLCHAIN` on the first `go` command; you do not install Go.
- Dependencies are **vendored** (`vendor/`), so `go build`/`go test`/`make` work **offline** with no
  module download. The update script only runs `go mod download` to keep the module cache warm.
- `make lint` auto-installs `golangci-lint` **v1.64.5** to `$(go env GOPATH)/bin` on first run
  (needs network that once). Do not pin a different version — `.golangci.yml` expects v1.64.5.

### Build / test / lint (use local mode — there is no Docker by default)
The Makefile defaults to `BUILD_WITH_CONTAINER=true`, which builds inside the `kubeedge/build-tools`
Docker image and will fail on a bare VM. Always pass `BUILD_WITH_CONTAINER=false` for builds:
- Build one component: `make all WHAT=cloudcore BUILD_WITH_CONTAINER=false` (also `edgecore`, `keadm`, ...).
- Unit tests: `make test` (works as-is; does not use the build container).
- Lint: `make lint` (works as-is).
Binaries are written to `_output/local/bin/`. `cloudcore`/`edgecore` have no `--version` flag; use
`--minconfig` / `--defaultconfig`, or `keadm version`.

### Running the full cloud↔edge stack (non-obvious; the documented `kind` path does NOT work here)
`hack/local-up-kubeedge.sh` uses `kind`, but **kind cannot boot in this sandbox**: the cgroup-v2
namespace root is `domain threaded` and the outer environment does not delegate the `memory`/`io`
controllers, so kind's systemd node dies with `Failed to create /init.scope control group`. There is
also no systemd init (`tini` is PID 1), so the script's `systemctl` calls are no-ops.
To bring up cloudcore + edgecore for manual testing, use a lightweight control plane instead:
1. Start Docker + `containerd` manually (no systemd) — see the system prompt's Docker-in-Docker notes
   (fuse-overlayfs storage driver + iptables-legacy). Host `containerd` must use the
   **`fuse-overlayfs` snapshotter** (proxy plugin) — the default `overlayfs` snapshotter fails to
   mount here (`invalid argument`).
2. Run a control plane with `k3s server --disable-agent` (an edge node is NOT a kind/k3s node), apply
   CRDs from `build/crds/`, `kubectl create ns kubeedge`.
3. Generate configs with `cloudcore --defaultconfig` / `edgecore --defaultconfig`, point `kubeConfig`
   at the k3s kubeconfig, relocate `/etc/kubeedge` + `/var/lib/*` paths under `/tmp`, set the edge
   `token` from `kubectl -n kubeedge get secret tokensecret`, `hostnameOverride: edge-node`,
   `mqttMode: 0`, and (because controllers are not delegated) `cgroupsPerQOS: false` +
   `enforceNodeAllocatable: []`. Start edgecore with `CHECK_EDGECORE_ENVIRONMENT=false`.
This reliably gets `edge-node` to **Ready** in `kubectl get nodes` (the core cloud↔edge flow) and
delivers cloud-created Pods down to the edge.

### Known environment limitations (not bugs)
- **Edge Pods cannot reach `Running`.** runc/containerd (and cri-dockerd) need a valid cgroup-v2
  `domain` cgroup, but the sandbox root is `domain threaded`, so pod sandbox creation fails with
  `cannot enter cgroupv2 ".../k8s.io" with domain controllers -- it is in an invalid state`. This is
  the same cgroup-delegation limitation that blocks kind. Node registration + cloud→edge scheduling
  still work.
- CNI bridge networking fails (`Extension comment revision 0 not supported` — kernel lacks
  `xt_comment`); use `hostNetwork: true` pods for edge tests.
- `sudo`/uid-0 here cannot write files owned by another user even with `0666`; `chown root:root` a
  config file before a root process (e.g. `edgecore`) rewrites it.
