---
title: "pc01 down: 14G guest OOM-kills 15.6G host; 12G is the ceiling"
author: Yuri
date: 2026-12-11
branch: main
id: l-eb771a46
scope: repo
status: active
src: agent
---

pc01 (vm100 on proxmox-pc01) was down 2026-11-16 → 2026-12-11. Root cause: someone hand-edited /etc/pve/qemu-server/100.conf memory 12288→14336 on Dec 2 20:21:50 UTC (no qmset task = direct file edit; 12 rapid UI start attempts + vncproxy console just before, root@pam). 14G guest + ~2G PVE overhead > 15.57G host → every start OOM-kills kvm (journal: kvm anon-rss 14G, OOM 11:22:39, "QEMU exited with code 1"), sometimes thrashing swap ~35 min first (host wedged: ping OK, TCP accepts, SSH banner/8006 timeouts — same signature as 2026-10-14 wedge). Fix: PUT config memory=12288 via PVE API (matches git), start, node Ready in ~2 min.
Rules of this host: max guest RAM ≈ 12–13G with GPU passthrough (vfio) — 12G is the proven-fit size (2026-10-14 PM). Crossplane reconcile on environmentvm/talos-pc01 is PAUSED since Nov 10 (ReconcilePaused condition), so git values CANNOT correct host drift — manual PVE edits persist silently. pvedial (root@pam!pvedial token, Yuri's TUI) also starts/stops VMs and times out ("got timeout") on wedging starts. VM 102 workstation needs 16G = can never start on this host. Investigate via PVE API creds in crossplane-system/proxmox-creds (root item in 1P is stale).
