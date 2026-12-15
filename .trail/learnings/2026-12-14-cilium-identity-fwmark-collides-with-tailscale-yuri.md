---
title: Cilium identity fwmark collides with Tailscale bypass rules; fixed with RoutingRuleConfig
author: Yuri
date: 2026-12-14
branch: main
cost: { minutes: 125, tokens: 177809 }
id: l-e58f96e1
scope: repo
status: active
src: agent
touches:
  - nostos/templates/pc01.yaml
  - k8s/applications/cilium.yaml
  - nostos/templates/macintel01.yaml
  - k8s/applications/exporter.yaml
---

## Decided
- Every node template in nostos/templates/ ends with four RoutingRuleConfig docs (priorities 5200-5203, fwMark/fwMask 0x100, 0x200, 0x400, 0x800 -> table 52). They make any packet carrying a Cilium magic (fwmark bits 0x0f00) consult Tailscale's table 52 before Tailscale's own rules 5210-5250.
- Reason: Cilium puts the pod identity in the upper 16 bits of the mark (VXLAN outer packets: bpf/bpf_overlay.c cil_to_overlay, unconditional). Tailscale's rules send fwmark 0x80000/0xff0000 to main/default. A pod whose identity has low byte 0x08 had its VXLAN leave by the LAN default route: all cross-node traffic lost, no Cilium drop logged (budget-worker identity 15368, budget-temporal-matching 9224; cilium/cilium#36104).
- Mark-based rules, not a 'to 100.64.0.0/10' rule: rpi01 reaches the control plane's 192.168.68.x through table 52 (accept-routes), so a destination rule would need per-node prefixes.
- macintel01 advertises its own LAN address as a /32 (TS_ROUTES=192.168.68.0/24,192.168.68.91/32 in nostos/templates/macintel01.yaml). macintel01 is the one node registered on its LAN IP, so 192.168.68.91 is its Cilium tunnel endpoint.
- Reason: rpi01 (offsite, --accept-routes) sent VXLAN for 192.168.68.91 to the tailnet's primary router for the /24 (tp1). tp1 forwarded it onto the LAN un-NATed, because Cilium's raw-table NOTRACK on udp/8472 keeps Tailscale's MASQUERADE from applying. It reached macintel01 on enp0s1 with source 100.102.238.43, and Tailscale's ts-input rule (drop 100.64.0.0/10 sources not arriving on tailscale0) dropped it. With the /32 the traffic arrives on tailscale0.
- This is the same signature as the 2026-07-05 cross-family-vxlan postmortem ('dies at kernel decap, zero BPF drops'): the drop is in iptables ts-input, which is why cilium monitor shows nothing.
- The firecrawl seccomp profile (machine.seccompProfiles in every nostos/templates/*.yaml; source of truth is deploy/docker/firecrawl-local/seccomp.json in yurifrl/jobs-exporter) now also allows the 30 syscalls Docker's default profile gained after Playwright's copy was cut (openat2, close_range, faccessat2, pidfd_open...) plus clone3.
- Reason: the profile is applied before runc's own init finishes. Without openat2 and friends, runc init SIGSEGVs in cgo (libpathrs pathrs_procfs_open), which looks like the app crashing. Without clone3, glibc gets EPERM (not ENOSYS, so no fallback to clone) and the app dies with 'OS can't spawn worker thread'.
- The exporter chart's NetworkPolicy for firecrawl now admits 169.254.7.127/32 on 3002 and port 15008 from the api/worker pods. Istio ambient rewrites kubelet probes to that link-local source and carries mesh traffic on 15008; a policy that lists only the app port leaves the pod never Ready (Cilium: Policy denied 169.254.7.127 -> pod).

## Tried and ruled out
- Cilium enableIdentityMark: false - only gates bpf_lxc/bpf_host; cil_to_overlay still sets the identity mark (checked in v1.20.5 source).
- Tailscale has no setting for its marks or rules (wgengine/router/osrouter/router_linux.go); its comments say the priority gaps exist so an admin can insert rules.
- rp_filter: 0 on every interface on both nodes.
- Cilium rejecting the outer source: other LAN nodes send to macintel01 from 192.168.68.x while registered as 100.x, and that works.

## Watch out
- Identities with low byte 0x04 still match Tailscale's netfilter mark 0x40000/0xff0000 (ts-postrouting MASQUERADE, ts-forward ACCEPT). No effect seen: argo-workflows-server (5892) and ate-api-server (29956) answer across nodes. Routing rules do not touch this.
- A new node template must carry the same four docs.
- nostos apply rpi01 fails from the LAN (config ip is the offsite 192.168.9.170); render, then talosctl -e 192.168.68.91 -n 100.102.238.43 apply-config --mode no-reboot --file <rendered>.
- Check on a node: ip route get <peer 100.x> mark 0x3c080400 must say dev tailscale0 table 52.
- Any node that registers on a LAN IP while an offsite node reaches it via a shared /24 subnet route will hit this; it needs its own /32.
- Diagnose with: iptables -L ts-input -v -n -x on the receiving node (DROP counter climbs), and talosctl pcap -i <lan-nic> (no --bpf-filter: it wants tcpdump -dd format) then tcpdump -e -r locally.
- Symptom in Cilium: cilium-dbg status --verbose shows host connectivity OK but endpoint connectivity timed out, 6/7 reachable.
- macintel01 was the only template without the profile; a new node template needs it too. All seven copies must stay identical to the exporter repo file.
- Every nostos apply renders a fresh Tailscale auth key, so the ExtensionServiceConfig changes and Tailscale restarts on that node. Applying to all nodes blips the tunnels; Longhorn volumes attached across nodes detach and their pods get replaced (vmsingle was replaced on each apply round on 2026-12-15).
- The cluster ran Cilium 1.20.4 until 2026-12-15 although git said 1.20.5: the app's sync had been failing on 'failed to load initial state' (apiserver overload) and stopped after 5 retries. A manual sync rolled the DaemonSet.
