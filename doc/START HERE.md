# IP Dashboard — START HERE

**What:** public cycling dashboard for Münster & Osnabrück
**URL:** https://ipdashboard.uni-muenster.de (`/muenster`, `/osnabrueck`)
**Runs on:** university Kubernetes, cluster `wwukube-prod-ms1`, namespace `ip-dashboard`
**Status:** running. Official development ended 2024. Maintenance is inherited.

## Is it down? Do this first

```bash
wwukube login          # always first, the session dies on every reboot
kubectl config use-context wwukube-prod-ms1
kubectl config set-context --current --namespace=ip-dashboard
kubectl get pods
```

Then see `HANDOVER.md` §6 ("If the site is down").

**Two rules that prevent most disasters:**
1. Restart **one** deployment at a time, never several at once.
2. Never `kubectl apply` the `deployment` branch. Read `architecture.md` §9 first.

## Who to ask

| Who | For what |
|---|---|
| Luca | current maintainer |
| Alex | previous maintainer, still reachable as a student: ‹contact› |
| Professor ‹name› | decisions, ownership |
| Sven | owner of the `sitcomlab` GitHub org |
| ZIV Kubernetes support | cluster access, quota |

GitLab `ip-deployment` also has the **Geoinformatics fallback account** as admin. Never remove it.

## Documents, in reading order

| File | Read when |
|---|---|
| `HANDOVER.md` | first: current state, open items, deadlines |
| `deploy-runbook.md` | you want to change the frontend |
| `architecture.md` | you need to understand how it fits together |
| `access-and-credentials.md` | a login or token fails, or someone is leaving |
| `../log/` | history and reasoning behind past fixes |
