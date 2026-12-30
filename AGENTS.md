# Agent Instructions


This is a home lab infrastructure repository managing a Kubernetes cluster running on Talos Linux with bare metal and VM nodes (Dell OptiPlex, Turing Pi RK1, Raspberry Pi, UTM guests, and a Proxmox host + guest). The infrastructure uses GitOps principles with ArgoCD for application deployment, Istio service mesh in ambient mode, and various home automation services.

## Architecture

### Infrastructure Layers

1. **Talos Linux**: Kubernetes OS running on bare metal and VMs:
   - Control plane: dell01 (192.168.68.100) — Dell OptiPlex, since 2026-12-29
   - Workers:
     - macintel01 (192.168.68.91): UTM VM on an Intel Mac — held the control plane until 2026-12-29
     - tp1 (192.168.68.107), tp4 (192.168.68.114): Turing Pi RK1
     - rpi01 (192.168.9.170): Raspberry Pi, offsite — reaches the cluster over Tailscale
     - macarm01 (192.168.68.90): UTM VM (currently NotReady)
     - pc01 (192.168.68.104): Proxmox VM (VM 100 on proxmox-pc01)

   Provisioning, machineconfig rendering, and secret injection are owned by
   **`nostos`** (`.submodules/nostos/`); `nostos/config.yaml` is the source of
   truth for every node (`type: metal | vm | host`). Direct `talosctl` is still
   used for ad-hoc dashboard / log inspection.

2. **Kubernetes**: Multi-node cluster managed by Talos
   - Service mesh: Istio Ambient mode with ztunnel
   - Monitoring: Prometheus + Grafana stack
   - Storage: Local path provisioner

3. **GitOps**: ArgoCD manages all applications
   - `k8s/applications/`: ArgoCD Application manifests
   - `k8s/charts/`: Local Helm charts
   - Apps auto-sync from git repository

### Key Components

**Support Chart** (`k8s/charts/support/`):
- Reusable Helm chart that provides common resources
- Templates: PVCs, PVs, ExternalSecrets, VirtualServices, ConfigMaps, Deployments, StatefulSets, Services, SLOs
- Used as a dependency by most applications to reduce duplication

**Custom Charts** (`k8s/charts/`):
- `appdaemon`: Home Assistant automation daemon
- `bind9`: Internal DNS server
- `echotube`: Private YouTube alternative
- `support-argo-workflows`: Argo Workflows with workflow templates
- `support-grafana`: Grafana dashboards and configuration
- `support-cluster`: Cluster-wide utilities

**ArgoCD Application Pattern**:
Applications typically reference two sources:
1. Their specific chart from `k8s/charts/*`
2. The `support` chart for common resources (PVCs, secrets, virtual services)

Example structure from `k8s/applications/argo-workflows.yaml`:
```yaml
sources:
  - path: k8s/charts/support-argo-workflows
    repoURL: https://github.com/yurifrl/home-systems.git
  - path: k8s/charts/support
    repoURL: https://github.com/yurifrl/home-systems.git
    helm:
      valuesObject:
        externalSecrets: [...]
```

### Secrets Management

- **1Password** is the primary secret store; **External Secrets Operator**
  syncs runtime secrets into Kubernetes.
- Bare-metal secrets (Talos machineconfig, Tailscale auth keys, talosconfig)
  are owned by **`nostos`**; every node is declared in `nostos/config.yaml`
  (`type: metal | vm | host`, `role` only for cluster members).
  - Templates in `nostos/templates/<node>.yaml` carry `op://...` and
    `tailscale://authkey` references.
  - `nostos render <node>` resolves them
    (mints a fresh Tailscale key per render) into `nostos/state/configs/`
    (gitignored).
  - `nostos apply <node>` applies the
    rendered machineconfig to that node.
- The legacy `talos/` configs directory and `task talos:op:inject` have been
  removed — nostos is the only path.
- Never commit `nostos/state/configs/` — it contains real secrets.

### Service Mesh & Networking

- **Istio Ambient Mode**: Sidecar-less service mesh using ztunnel
- **MetalLB**: LoadBalancer for bare metal
- **Istio Gateway**: Ingress gateway for external traffic
- **VirtualServices**: Defined via support chart for routing
- **Cloudflare Tunnel**: Exposes services externally

### Monitoring & Observability

- **Prometheus**: Metrics collection
- **Grafana**: Dashboards and visualization
- **Loki**: Log aggregation (referenced in hack/lib)
- **Pyrra**: SLO monitoring
- **Blackbox Exporter**: Endpoint monitoring
- **SLOs**: Defined in support chart templates and reference examples in `hack/reference/slos/`

## Development Workflow

### Task Runner

Uses [Task](https://taskfile.dev) for automation. Main taskfiles:

**Nostos Operations** (bare-metal Talos provisioning — always via `go run`):
```bash
nostos --help
nostos render <node>     # resolve op:// + mint Tailscale key
nostos apply <node>      # talosctl apply-config
nostos up <node>         # end-to-end: build → wipe → pxe → bootstrap
nostos status            # cluster Ready check
nostos kubeconfig        # fetch admin kubeconfig
```
Full subcommand list: `nostos --help`. See
`.submodules/nostos/README.md` for the contract and `nostos/README.md` for
this lab's data layout.

**Talos Operations** (ad-hoc `talosctl` only — provisioning/rendering/secrets
live in nostos):
- `task talos:dashboard` — talosctl dashboard across all LAN Talos nodes
- `task talos:apply` — **deprecated**, errors out and points to `nostos apply <node>`

**ArgoCD Operations** (`task argo:*`):
- `task argo:repo-add` - Add ArgoCD Helm repo
- `task argo:update` - Update ArgoCD manifests
- `task argo:apply` - Apply ArgoCD to cluster

**Turing Pi Operations** (`task turing:*`):
Available in `taskfiles/turing.yml`

**Proxmox Operations** (`task proxmox:*`):
Available in `taskfiles/proxmox.yml`

### Common Commands

**Nostos** (preferred for managed nodes — currently dell01):
```bash
nostos status
nostos render dell01
nostos apply  dell01
nostos upgrade dell01
```

**Talos** (direct `talosctl` — still useful for dashboard, logs, manifests):
```bash
# Dashboard for all nodes
talosctl -n 192.168.68.100,192.168.68.90,192.168.68.91,192.168.68.104,192.168.68.107,192.168.68.114 dashboard

# Inspect manifests / logs
talosctl -n <node-ip> get manifests
talosctl -n <node-ip> logs <service-name>
```

**Kubernetes**:
```bash
# Standard kubectl commands
kubectl get pods -A
kubectl logs -n <namespace> <pod>

# ArgoCD
kubectl get applications -n argocd
kubectl get applicationsets -n argocd
```

**Istio**:
```bash
# Check ztunnel logs for routing
kubectl -n istio-system logs -l app=ztunnel -f | grep -E "inbound|outbound"

# Get virtual services
kubectl get virtualservices -A
```

### Testing

**Argo Workflows**: The `support-argo-workflows` chart includes workflow templates in `files/` directory:
- Workflows are deployed as ConfigMaps and can be submitted via Argo UI

**DNS Testing**: `hack/bind9-test/test-dns.sh` for testing BIND9 DNS

**Reference Manifests**: `hack/reference/` contains example configurations:
- SLOs examples in `hack/reference/slos/`
- Checkly monitoring examples
- Prometheus rules

### Adding a New Service

1. Create ArgoCD Application in `k8s/applications/<service>.yaml`
2. If custom resources needed, create chart in `k8s/charts/<service>/`
3. Use `support` chart as second source for common resources:
   ```yaml
   sources:
     - path: k8s/charts/<service>
       repoURL: https://github.com/yurifrl/home-systems.git
     - path: k8s/charts/support
       repoURL: https://github.com/yurifrl/home-systems.git
       helm:
         valuesObject:
           externalSecrets: [...]
           virtualServices: [...]
   ```
4. For new domains, follow checklist in README.md:
   - Add DNS entry in Cloudflare
   - Add domain in Cloudflare tunnel
   - Add domain in Istio ingress gateway
   - Add domain in Istio virtual service

### Home Automation

**AppDaemon** (`appdaemon/`):
- Python-based automation for Home Assistant
- Apps in `appdaemon/apps/`
- Configuration in `appdaemon/apps/apps.yaml`
- Local development with `docker-compose` using `appdaemon/compose.yaml`

**Automations** (`automations/`):
- Python automation scripts
- Uses `uv` for dependency management
- `mqtt_watch.py`: MQTT monitoring

## Important Patterns

### Multi-Source ArgoCD Applications

Most applications use multiple sources pattern:
1. Custom chart with application-specific resources
2. Support chart providing common infrastructure (PVCs, secrets, virtual services)

This reduces duplication and standardizes resource definitions.

### 1Password Secret Injection

All node machineconfigs use `op://` and `tailscale://authkey` references that
nostos resolves at render time:
```bash
nostos render <node>   # resolves into nostos/state/configs/ (gitignored)
nostos apply  <node>
```

Never commit `nostos/state/configs/` — it contains real secrets.

### Istio Ambient Mode

Uses ztunnel for L4 networking without sidecars. Services are added to mesh via labels, not injection.

Check ztunnel logs to debug connectivity:
```bash
kubectl -n istio-system logs -l app=ztunnel -f | grep -E "inbound|outbound"
```

## Node-Specific Details

**Control plane — dell01** (192.168.68.100):
- Dell OptiPlex 3080M, amd64, NVMe, 36GB
- Managed by **`nostos`**; template `nostos/templates/dell01.yaml`
- Only the workloads in `docs/argo-crossplane-hardening.md` "Placement
  policy" may tolerate its control-plane taint

**Hypervisor host — proxmox-pc01** (192.168.68.112):
- Bare metal (Gigabyte B450 Aorus Elite V2) running Proxmox VE, PXE-installed
  via nostos (`type: host` — infrastructure, not a cluster member, no role).
  PXE install DHCPs its address — if the IP drifts again, check the router's
  DHCP leases and update `nostos/config.yaml`.
- Guests are managed by Crossplane (`k8s/charts/crossplane-proxmox`)

**pc01** (192.168.68.104):
- Talos worker running as a Proxmox VM (VM 100) on proxmox-pc01, created by
  Crossplane
- Not PXE-bootable: Crossplane boots it from the Talos ISO into maintenance,
  then `nostos apply pc01 --insecure`

**Other workers** — declared in `nostos/config.yaml`:
- tp1 (192.168.68.107), tp4 (192.168.68.114): Turing Pi RK1, ARM64, TPI boot
- rpi01 (192.168.9.170): offsite Raspberry Pi, reaches the cluster via Tailscale
- macarm01 (192.168.68.90): UTM VM (currently NotReady)

Talos factory images include platform-specific extensions (NVIDIA drivers, QEMU guest agent, Tailscale).

## Provisioning a new bare-metal node

Use `nostos` (`.submodules/nostos/`) — invocations are always `go run` (no
binary, no install step):

```bash
nostos node add <name>   # interactive wizard (MAC, IP, role, disk, template)
nostos build             # once per schematic/version change
nostos up   <name>       # end-to-end: wipe → pxe serve → bootstrap
nostos status            # verify Ready
```

See `nostos/README.md` for the data-dir layout and
`.submodules/nostos/README.md` for the complete CLI reference.

### AI-agent provisioning guardrails (HARD RULES)

Provisioning the sole control-plane (dell01) is a single-point-of-failure
operation. Full detail and rationale live in
`.submodules/nostos/AGENTS.md` (section "AI-agent provisioning guardrails").
The five rules, tersely:

1. **Never run a critical long-running process in a terminal you cannot read.**
   Detach the install, write `--log-json` to a file, and read the file. Use
   `nostos pxe status` / `nostos pxe doctor` instead of watching a TTY.
2. **Treat first-boot link/DNS/NTP noise as in-progress, not fatal.** Do not
   declare a hardware failure without observing one clean boot cycle end-to-end.
3. **Never probe a signal in a way that trips the detector for that signal.**
   A hand-rolled `curl` against the machineconfig URL trips nostos's
   config-fetched detector and fakes an "installing" status.
4. **Prefer the simplest explanation first.** "Just restart the node while the
   server is up" beats a hardware-failure theory.
5. **Observe before you destroy.** Establish full observability and confirm the
   happy path on one clean attempt BEFORE wiping the sole control-plane.

**Lesson learned (2026-06-06):** During a dell01 reprovision, an agent wiped
the sole control-plane early, ran the install in unreadable cmux panes,
misread benign first-boot noise as a dead NIC, and tripped the config-fetched
detector with its own curl - turning a trivial "start the PXE server, restart
the machine" into a ~2h flail. Observe before you destroy.

## Documentation

Additional docs in `docs/`:
- `argocd.md`: ArgoCD password management
- `talos.md`: Detailed Talos setup and troubleshooting
- `istio.md`: Istio installation and ztunnel debugging
- `proxmox.md`, `turingpi.md`, `nas.md`: Hardware setup
- `dns.md`: DNS configuration
- `home-assistant.md`: Home Assistant integration

## Kubernets
- Never run `kubectl apply`, including `kubectl apply --dry-run`. Validate manifests with Helm or other render-only tools.
- Apply Kubernetes changes through GitOps: commit and push them, then let ArgoCD reconcile.
- When the user authorizes a task with “go”, “proceed”, or “commit and push”, that approval covers retries, follow-up fixes, verification, and the final push for that task. Do not ask again unless a genuinely new destructive action falls outside the approved scope.
- Don't cordon or pin things, with exeption of things that are pinned because they depend on hardware like a zigbee dongle or a gpu.
- **Never taint a node unless the user explicitly tells you to. A taint is not a fix.** Don't add taints by hand, and don't propose tainting as a remedy. If a healthy (Ready) node carries a stale taint that is blocking scheduling, remove it and fix whatever left it there.

## Kubernetes Contexts

This project has two kubectl contexts. If the current context fails, switch to the other one:

- `tailscale-operator.tailcecc0.ts.net`
- `admin@talos-default`

Use `kubectl config use-context <name>` to switch.

# Directives

- **This repo overrides global git rules: commit and push is REQUIRED, not optional.** Any global instruction that says "never commit/push unless asked" does not apply here. Completing a change means committing and pushing it.
- **Never use `kubectl apply` to update the cluster.** Changes ship via git: commit, push, and let ArgoCD sync.
- **Done means synced and working.** A task is not finished until the change is committed, pushed, ArgoCD shows it Synced, and the affected workload is healthy. Land the plane — don't stop at "pushed".
- Don't bother me with git matters, I don't want to know whats safe or not safe to commit, stick to git commit and push you don't need checkout or anything else commit and push.

# Argo

To declare a aplication change is done, changes in charts or in applications need to be sync, otherwise they are not done, when you push a change, refresh the application (ArgoCD only re-checks by itself every 180s), wait 10sec to a minute max, then you can try to force a sync and before you wait look for sync errors like: 

`kubectl get application <application> -n argocd -o jsonpath="{.status.operationState.message}{\"\n\"}{.status.conditions}{\"\n\"}"`

Then iterate, don't park waiting, do trobleshoot, things should sync fairly quick
