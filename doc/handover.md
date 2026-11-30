# IP Dashboard — Handover

**From:** Alex · **To:** Luca Venier, Chris Kray
**Date:** 2026-11-30
**Status at handover:** ✅ running, all pods healthy, live frontend tag `corner-weights-4`

Read this first. Everything else is in `doc/`.

## 1. The 60-second version

- Public dashboard for Münster/Osnabrück cycling data: `https://ipdashboard.uni-muenster.de`
- Runs on the university Kubernetes (`wwukube-prod-ms1`, namespace `ip-dashboard`)
- Four deployments: `frontend` (Next.js), `nginx` (proxy), `bi-backend` (Django), `bikeinfra` (Node.js)
- **No CI/CD.** Deploys are done by hand from the faculty ThinkPad. See `deploy-runbook.md`.
- **No staging.** Every deploy goes straight to production.

## 2. Documents

| File | Read when |
|---|---|
| `HANDOVER.md` | first |
| `deploy-runbook.md` | you need to change the frontend |
| `architecture.md` | you need to understand how it fits together, or something broke |
| `access-and-credentials.md` | a login/token fails, or before anyone leaves |
| `../log/` | history of past sessions and the reasoning behind fixes |
| `../cluster-snapshot.yaml`, `../istio-snapshot.yaml` | the real cluster state, if manifests are needed |

## 3. Who has access

| System | Who |
|---|---|
| Kubernetes namespace `ip-dashboard` | Alex, **Luca (verified)** |
| GitLab `ip-deployment` (`gitlab.git.nrw`) | Alex, **Luca (Maintainer)**, **Geoinformatics fallback account (admin)** |
| GitHub `sitcomlab/iip-dash_2` | Alex · ‹Luca: invite pending› |
| GitHub `Rajasirpi/IP-OSeM-Backend` | personal account of departed developer — **transfer requested via Caro** |
| GitHub `niebl/OSMBicycleInfrastructure` | personal account of departed developer — **owner unreachable** |
| Build machine (ThinkPad P14s Gen 2a) | ‹who has it now› |

Alex remains reachable as a student after the contract ends: ‹contact›.

## 4. 🔴 Deadlines

| What | When | Owner | Consequence if missed |
|---|---|---|---|
| **Deploy-token-45 expires** | ‹exact date› | Luca | Site goes down at the next pod reschedule. **This exact thing caused the Feb 2026 outage.** Extend in GitLab → `ip-deployment` → Settings → Repository → Deploy tokens. Procedure: `access-and-credentials.md` §4C. |
| Personal GitLab token (docker push) | ‹date› | whoever deploys | can't push images; 5-min fix |
| TLS certificate | 2027-02-08 | nobody | auto-renews via cert-manager |

## 5. Open items

| # | Item | Owner | Priority |
|---|---|---|---|
| 1 | Extend deploy-token-45 (see §4) | Luca | 🔴 |
| 2 | Transfer both backend repos into `sitcomlab` org | professor / Caro | 🔴 |
| 3 | Block Django admin: uncomment the two `return 404` blocks in ConfigMap `nginx-config`, restart nginx | Luca | 🟠 security |
| 4 | Decide where credential values are stored (not the faculty-wide cloud) | professor | 🟠 |
| 5 | Decide on backups for PVCs (`reclaimPolicy: Delete`, no backups) | professor | 🟠 |
| 6 | Delete dead secrets `regcred`, `gitlab-regcred` | Luca | 🟡 |
| 7 | Pin `nginx:latest` → `nginx:1.27`; `node:latest` → `node:20-bookworm`; `npm install` → `npm ci` | Luca | 🟡 |
| 8 | Fix `.gitmodules` to HTTPS after repo transfer | Luca | 🟡 |
| 9 | Unresolved touch issue on MacBook + Magic Mouse | — | low |

Seed data backup: the three GeoJSON files from `/app/tracks` are copied to ‹faculty cloud location›.

## 6. If the site is down

```bash
wwukube login                      # always first, sessions die on reboot
kubectl get pods
kubectl get events --sort-by=.lastTimestamp | tail -20
```

| You see | Likely cause | Go to |
|---|---|---|
| `ImagePullBackOff` | deploy token expired | `access-and-credentials.md` §4C |
| `FailedCreate … exceeded quota` | too many restarts at once | `architecture.md` §8 |
| frontend broken after a deploy | bad build | `kubectl rollout undo deployment/frontend` |
| `invalid_client` from kubectl | you rebooted | `wwukube login` |
| everything Running but site down | nginx / Istio | `kubectl logs deploy/nginx` |

**Golden rules:** restart one deployment at a time. Never `kubectl apply` the `deployment` branch without reading `architecture.md` §9 first.

## 7. People

| Who | Role | Contact |
|---|---|---|
| Professor ‹name› | owner, decisions | ‹› |
| Luca | maintainer from now on | ‹› |
| Alex | previous maintainer, reachable as student | ‹› |
| Caro | original developer (`IP-OSeM-Backend`) | Discord via Alex |
| ZIV Kubernetes support | cluster access, quota | ‹› |
