---
title: Cilium identity fwmark collides with Tailscale bypass rules; fixed with RoutingRuleConfig
author: Yuri
date: 2026-12-14
branch: main
cost: { minutes: 40, tokens: 0 }
id: l-e58f96e1
scope: repo
status: active
src: agent
touches:
  - nostos/templates/pc01.yaml
  - k8s/applications/cilium.yaml
---

## Decided
- Every node template in nostos/templates/ ends with four RoutingRuleConfig docs (priorities 5200-5203, fwMark/fwMask 0x100, 0x200, 0x400, 0x800 -> table 52). They make any packet carrying a Cilium magic (fwmark bits 0x0f00) consult Tailscale's table 52 before Tailscale's own rules 5210-5250.
- Reason: Cilium puts the pod identity in the upper 16 bits of the mark (VXLAN outer packets: bpf/bpf_overlay.c cil_to_overlay, unconditional). Tailscale's rules send fwmark 0x80000/0xff0000 to main/default. A pod whose identity has low byte 0x08 had its VXLAN leave by the LAN default route: all cross-node traffic lost, no Cilium drop logged (budget-worker identity 15368, budget-temporal-matching 9224; cilium/cilium#36104).
- Mark-based rules, not a 'to 100.64.0.0/10' rule: rpi01 reaches the control plane's 192.168.68.x through table 52 (accept-routes), so a destination rule would need per-node prefixes.

## Tried and ruled out
- Cilium enableIdentityMark: false - only gates bpf_lxc/bpf_host; cil_to_overlay still sets the identity mark (checked in v1.20.5 source).
- Tailscale has no setting for its marks or rules (wgengine/router/osrouter/router_linux.go); its comments say the priority gaps exist so an admin can insert rules.

## Watch out
- Identities with low byte 0x04 still match Tailscale's netfilter mark 0x40000/0xff0000 (ts-postrouting MASQUERADE, ts-forward ACCEPT). No effect seen: argo-workflows-server (5892) and ate-api-server (29956) answer across nodes. Routing rules do not touch this.
- A new node template must carry the same four docs.
- nostos apply rpi01 fails from the LAN (config ip is the offsite 192.168.9.170); render, then talosctl -e 192.168.68.91 -n 100.102.238.43 apply-config --mode no-reboot --file <rendered>.
- Check on a node: ip route get <peer 100.x> mark 0x3c080400 must say dev tailscale0 table 52.
