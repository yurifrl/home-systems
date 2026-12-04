---
title: Replace syscd.tech with syscd.space
date: 2026-12-04
description: Remove the lapsed syscd.tech domain from the cluster, values, nixos and dotfiles, and move its tailnet-only role to syscd.space.
tags: [dns, domains, istio, cert-manager, external-dns, cloudflare, tailscale]
---

# Replace syscd.tech with syscd.space

## Where things stand (checked 2026-12-04)

- `syscd.tech` is gone: its nameservers are GoDaddy parking and `*.syscd.tech`
  no longer resolves. Every tailnet-only hostname is down by name today.
- `syscd.tech` is the **tailnet-only** domain: unproxied `*.syscd.tech` A record
  to the gateway VIP `192.168.68.201`, served by the `tailscale` Istio Gateway
  with the `syscd-tls` Let's Encrypt certificate. 40 live VirtualServices carry
  a `.syscd.tech` host; 5 are reachable **only** there (`ax`, `temporal`,
  `budget-temporal`, `exporter-temporal`, plus the admin hosts by policy).
- `syscd.space` is registered (Namecheap, expires 2027-08-06) and delegated to
  Cloudflare nameservers, but **Cloudflare has no zone for it** (the nameservers
  answer REFUSED), so it does not resolve either.
- `syscd.space` is already claimed in config by the workstation Cloudflare
  tunnel (`herdr`, `board-games`, `tilt`, `incidents-admin`) and a
  `*.syscd.space` Cloudflare Access app. Those are dead too, for the same
  reason.
- Deadline: `syscd-tls` covers `*.syscd.tech` **and** `*.syscd.dev`. It renews
  on 2027-01-17 and expires 2027-02-01. The renewal cannot pass the DNS check
  for `syscd.tech`, so `*.syscd.dev` loses its certificate too unless this is
  done first.
- Risk while it stays: whoever picks up `syscd.tech` receives whatever still
  points at it: `AX_SERVER` (plain HTTP), the hermes `base_url`, `OLLAMA_HOST`,
  and mail to `yuri@syscd.tech` (ACME contact and dex login email).

## Decisions (answered 2026-12-04)

1. **Workstation use of `syscd.space` is removed**, to be solved later: the
   `herdr`, `board-games`, `tilt` and `incidents-admin` tunnel hosts go away.
   The cluster takes the `*.syscd.space` wildcard (unproxied A to
   `192.168.68.201`).
2. **`cert@yurifrl.dev` replaces `yuri@syscd.tech`** as the ACME contact and
   the dex login email.

## Step 0: outside git (yours)

- Add `syscd.space` as a zone in the Cloudflare account. If Cloudflare assigns
  nameservers other than `garrett` / `norah`, update them at Namecheap.
- Confirm the three API tokens can edit the new zone: cert-manager
  (`cloudflare-api-token-cert-manager`), external-dns
  (`cloudflare-api-token-secret`), and the Crossplane Cloudflare provider.
- Remove the `syscd.tech` zone from Cloudflare if it is still listed.
- Check: `dig +short NS syscd.space` returns Cloudflare nameservers.
- Status 2026-12-04 19:35: zone reported added, but the registry still
  delegates to `garrett` / `norah` and both answer REFUSED. The new zone most
  likely got a different nameserver pair; set that pair at Namecheap.

## Step 1: cluster edge (this repo)

| File | Change |
| --- | --- |
| `k8s/charts/support-cluster/templates/cert-issuer.yaml` | `dnsZones`: `syscd.tech` to `syscd.space`. `syscd-tls` `dnsNames`: `*.syscd.tech` to `*.syscd.space`. ACME `email`. |
| `k8s/charts/support-cluster/templates/gateways.yaml` | `tailscale` Gateway: `*.syscd.tech` (ports 80, 443) and `ax.syscd.tech` (18080), plus comments. |
| `k8s/applications/external-dns.yaml` | `tailscale` release `domainFilters`: `syscd.tech` to `syscd.space`. |
| `k8s/applications/istio-gateway.yaml` | Service annotation `external-dns.alpha.kubernetes.io/hostname: "*.syscd.space"`, plus comments. |
| `k8s/charts/dns-records/values.yaml` | `up.syscd.tech` record to `up.syscd.space`; comment. |
| `k8s/charts/support-cluster/values.yaml` | Comment only. |

cert-manager keeps serving the current certificate until the new one is issued,
so a failed issuance does not take `*.syscd.dev` down.

## Step 2: support chart (one change moves ~28 VirtualServices)

| File | Change |
| --- | --- |
| `k8s/charts/support/templates/_helpers.tpl` | `support.hosts`: the `tech` key and `.syscd.tech` suffix become `space` / `.syscd.space`. |
| `k8s/charts/support/values.yaml` | `global.domains.tech: true` to `space: true`; comment. |
| `k8s/charts/support/tests/virtualservice_test.yaml` | Expected host `test-service.syscd.space`. |

No application sets `domains.tech` explicitly, so the rename has no callers to
update.

## Step 3: applications with hand-written hosts or URLs

| File | What |
| --- | --- |
| `k8s/applications/budget.yaml` | hosts `budget`, `budget-admin`, `budget-temporal`; 2 env URLs `https://budget-temporal.syscd.tech`; comments |
| `k8s/applications/syscd-app.yaml` | hosts `app`, `admin`; 2 env URLs `https://temporal.syscd.tech`; comment |
| `k8s/applications/omniroute.yaml` | host; 2 base-URL env values |
| `k8s/applications/food-tracker.yaml` | hosts `food`, `food-admin`; comment |
| `k8s/applications/board-games.yaml` | hosts `bg`, `bg-admin` |
| `k8s/applications/exporter.yaml` | host `exporter-temporal`; comment |
| `k8s/applications/presenter.yaml` | host |
| `k8s/applications/dex.yaml` | static user `email`; comment |
| `k8s/applications/ax.yaml`, `syscd-temporal.yaml` | comments (hosts come from the chart) |
| `hack/appdaemon/compose.yaml` | `HA_URL` |
| `docs/syscd-temporal-rollout.md`, `k8s/charts/hermes/MERGE_NOTES.md` | doc text |
| `k8s/lib/{youtube-to-text,promlens,ynabu,yagp,envoy-filter-poc}.yaml` | archived apps, not deployed; update for consistency |

## Step 4: other repositories

| Repo | File | Change |
| --- | --- | --- |
| `home-systems-values` | `hermes/values.yaml` | hosts `hermes`, `hermes-pages` |
| `home-systems-values` | `cloudflare-access/values.yaml` | `bg-admin.syscd.tech` Access app (drop: the host is unproxied, so Access never applied); remove the `syscd-space` wildcard and `herdr` Access apps (deletionPolicy is Delete, so they are deleted in Cloudflare); `dnsRecords` stays empty; replace the "domain is dead" note; comments |
| `nixos` | `modules/workstation/cloudflared.nix` | remove the four `*.syscd.space` ingress hosts |
| `nixos` | `configuration-workstation.nix`, `modules/workstation/herdr-phone.nix` | `services.herdrPhone.enable = false` (its public URL and Access audience are gone); comments |
| `nixos` | `modules/gatus/config.yaml` | 6 monitor URLs (`alertmanager`, `ha`, `prometheus`, `zigbee2mqtt`, `httpbin`); comment |
| `nixos` | `docs/DEPLOYMENT-CHECKLIST.md` | domain list |
| `pvedial` | `README.md`, `internal/alertmanager/alertmanager.go` | example URL in docs and comments only |
| `DotFiles` | `home/.config/fish/conf.d/environment.fish` | `OLLAMA_HOST`, `AX_SERVER` |
| `DotFiles` | `home/.hermes/config.yaml` | `base_url` (2 places) and provider name |
| `DotFiles` | `.agents/skills/fish/SKILL.md` | example |

Then bump the three submodule pointers here. `DotFiles` vendors its own copy of
`nixos`; bump that too. `AX_SERVER` is set with `set -Ux`, so the old value
stays in fish universal variables until it is set again.

Also check by hand: the Home Assistant external URL and companion app, and any
browser bookmarks or OAuth redirect lists that name a `.syscd.tech` host (none
are in git).

## Left alone

Historical records keep the old name: `.agents/postmortems/2026-08-11-*`
(17 matches), `.agents/plans/2026-09-17_22-11-mecatl-remote-worker.md` (9),
`CHANGELOG.md` (1), `.graphify-out/` (5, regenerated).

## Done means

- `git grep 'syscd\.tech'` returns only the files under "Left alone".
- `helm unittest k8s/charts/support` passes.
- `kubectl get certificate -n istio-system syscd-tls` is Ready with
  `*.syscd.space` and `*.syscd.dev`.
- `dig +short argocd.syscd.space` returns `192.168.68.201`.
- From a tailnet device, `https://argocd.syscd.space`, `https://temporal.syscd.space`
  and `http://ax.syscd.space:18080` answer.
- No `herdr`, `board-games`, `tilt` or `incidents-admin` host on `syscd.space`
  in nixos or the Access values.
- `kubectl get virtualservices -A` shows no `.syscd.tech` host.
- ArgoCD: `support-cluster`, `external-dns`, `istio-gateway`, `dns-records` and
  every touched application Synced and Healthy.
- gatus monitors on the new hostnames are green.
