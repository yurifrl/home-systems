---
date: 2026-12-30
status: draft
incident_status: mitigated
sessions:
  - 3192d62f-54c7-461c-8c0c-e1011e172525
components:
  - macintel01
  - kube-apiserver
  - etcd
  - cnpg
  - longhorn
  - dell01
  - tp4
  - rpi01
  - crossplane
  - home-assistant
symptoms:
  - api server is down, kubectl TLS handshake timeout
  - control-plane load 80-130 on a 4-core VM
  - scheduler and controller-manager restarting on lost leader election
  - CNPG pg replicas not ready, primary fenced or failing over
  - Longhorn volumes faulted, engine I/O timeouts
failure_mode: control-plane-vm-cpu-starvation
affected_urls:
  - https://api.k8s.lan:6443
beads: []
memories: []
supersedes: []
related:
  - 2026-07-13-apiserver-crd-cache-oom
  - 2026-07-18-cnpg-supabase-down-no-alert
  - 2026-10-15-crossplane-provider-write-storm
---

# Postmortem: control plane starved of CPU on a throttled laptop VM

- **Severity/Impact:** Repeated cluster-API outages from 2026-12-27 to 2026-12-30.
  Shared Postgres ran on one copy or none for much of that time. Home Assistant,
  Crossplane and other apps failed with it. Local dumps and one cloud backup were
  taken during the incident.
- **Root cause (one line):** control-plane-vm-cpu-starvation, the sole control
  plane ran in a UTM VM on a 4-core Intel MacBook that macOS was throttling.

## What Happened

`macintel01` was the only control plane. First it lost its fast clocksource (the
TSC could not be calibrated at boot), which sent most CPU time into the kernel.
Setting `tsc_early_khz` fixed the clock but not the load: the Mac was thermally
throttled (`pmset -g therm` showed `CPU_Speed_Limit` between 48 and 26) and the
VM had been given 8 vCPUs on 4 physical cores. A slow API server made the
scheduler, controller-manager and Postgres primary lose their leases, which
added restarts and load. Postgres replicas fell out of step and could not rejoin.

On 2026-12-30 the control plane moved to `dell01` (36 GB) and `macintel01`
became a worker. That removed the API dependency on the laptop. It did not
remove the laptop: as an ordinary worker it receives pods and runs Longhorn
engines, and when it is overloaded those volumes time out (see the 21:00 UTC
entry in the timeline).

## Detection Gap (how we catch it next time)

- **What the user saw first:** "api server is down".
- **How we detect it before the user next time:** an external check on the API of
  whichever node is control plane. The gatus entry `kube-apiserver macintel01`
  in `.submodules/nixos/modules/gatus/config.yaml` still points at
  `100.65.212.5`, which is no longer the control plane; `dell01` is
  `100.82.148.37`. Whether that entry paged during this incident was not checked.
  The in-cluster `ControlPlaneAPIUnreachable` rule depends on the cluster it
  watches. No VMRule covers a faulted Longhorn volume.
- **Fix path once detected:** the Mitigation section below.

## Mitigation (runbook)

**API slow or down**
1. `curl -sk -m 20 -o /dev/null -w '%{http_code} %{time_total}\n' https://<control-plane>:6443/readyz`
   (401 means it is serving).
2. `talosctl -n <node> dashboard` for load and kernel CPU share.
3. On the Intel Mac: `pmset -g therm`. A `CPU_Speed_Limit` under 100 means the
   host is throttling and no cluster setting will compensate.
4. In the guest, check the clocksource. A fallback from `tsc` needs
   `tsc_early_khz` (recorded in `nostos/config.yaml`).

**Volumes faulted or timing out**
1. `kubectl -n longhorn-system get volumes.longhorn.io` and compare the attached
   node with `kubectl top nodes`. In this incident the engines sat on the
   overloaded node while their disk copies were on `tp4` and `tp1`.

**Postgres replica cannot rejoin**
1. Confirm the primary is healthy and a backup exists.
2. Delete that replica's PVC and pod so CNPG clones it again.
3. Do not cordon nodes to steer placement. With
   `disable-scheduling-on-cordoned-node=true`, Longhorn also stops using their
   disks and the new volume faults.

**Moving the control plane** (done in place, no disk wipe)
1. Snapshot etcd. Apply the control-plane machine config to the new node and
   reboot it so it joins etcd.
2. Point `api.k8s.lan` host entries on every node, and the Crossplane apiserver
   host settings, at the new address.
3. Apply the worker config to the old node, `etcd forfeit-leadership`,
   `etcd leave`, reboot.
4. Look for hand-set environment on controllers: `crossplane-init` carried the
   old address outside git.

## Dead Ends

- The slow clock looked like the whole cause. Fixing it did not stop the load
  from climbing again.
- Cutting the VM from 8 to 6 vCPUs assumed 8 physical cores. The Mac has 4.
- Moving ordinary pods off the control plane did not bring the load down enough.
- Rebuilds that placed a disk copy on the offsite `rpi01` never finished.
- Cordoning every node but the target disabled Longhorn on `tp4`, the only disk
  with room. Two rebuild attempts faulted for that reason.
- Moving `pg-1` to `macarm01`, already at 99% CPU, failed.

## Still Open (as of 2026-12-30 21:30 UTC)

- `pg-2` crash-loops on `macintel01`; its volume is faulted. `pg-1` (primary,
  `pc01`) and `pg-3` (streaming, `tp4`) are healthy.
- The `obsidian-config` and `state-hermes-0` volumes are faulted. Redis,
  Zigbee2MQTT, Home Assistant, Teleport and Hermes are down or degraded.
- Database disk copies are concentrated on `tp4`, which is at 99-100% memory.

## Timeline

### 2026-12-27 (times UTC)
- `11:08` API reported down. `macintel01` had been silent since about 03:38.
- `~12:43` Clock fallback identified; `tsc_early_khz=2304000` applied later.
- `13:35` API back. Only `pg-3` working, no backup configured.
- `14:07` Local dumps of all 15 databases verified.
- `15:19` Load about 148, databases down.
- `20:13` `CPU_Speed_Limit=48` reported from the Mac.

### 2026-12-28
- `13:12` `pg-3` up, first cloud backup complete.
- `14:12` No Postgres copy ready; primaries shutting down on lost leases.
- `15:52` Control plane closed to ordinary pods. Load still 40-60.
- `16:25` `CPU_Speed_Limit=26`.
- `22:18` Heat confirmed: fans near 6,300 rpm and still throttled.

### 2026-12-29
- `14:20` Load about 5, move postponed. `pg-1` and `pg-3` still broken.

### 2026-12-30
- `00:32` Control plane unreachable again (from about 20:00 UTC on 12-29).
- `00:50` Move to `dell01` requested.
- `01:09-01:50` `dell01` booted with new RAM, froze once, then passed a 30-minute watch.
- `13:45-14:45` Laptop could not reach the home network.
- `15:34` `dell01` is the control plane, `macintel01` a worker.
- `16:19` Crossplane and Home Assistant healthy.
- `16:36-19:17` Postgres rebuild attempts.
- `19:44` Postgres 3/3, primary on `pc01`.
- `~20:52-20:58` Disk copy transfers to an engine on `macintel01` dropped; both
  copies of `pg-2` failed at 20:58.
- `~21:10` Several volumes faulted or degraded; `macintel01` at 111% CPU.
