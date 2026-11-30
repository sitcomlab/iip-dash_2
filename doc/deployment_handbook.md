# IP Dashboard — Frontend Deployment Runbook

**Scope:** the Next.js frontend only (deployment `frontend`, image `ip-dash-2`).
Backends and nginx are not covered — see `architecture.md`.

**Last verified:** ‹date› · **Currently live:** `corner-weights-4`

> ⚠️ **There is no staging.** Deploying goes straight to production.
> Read §7 (Rollback) *before* you start.

## 1. Facts

| Thing | Value |
|---|---|
| Repo | `github.com/sitcomlab/iip-dash_2` |
| Deploy branch | `main` |
| Build machine | faculty ThinkPad P14s Gen 2a, working copy `~/iip-dash_2` |
| Registry | `registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2` |
| Cluster / namespace | `wwukube-prod-ms1` / `ip-dashboard` |
| Deployment / container | `frontend` / `frontend` |
| Live URL | `https://ipdashboard.uni-muenster.de` (`/muenster`, `/osnabrueck`) |
| Manifests | branch `origin/deployment` — ⚠️ stale, see §6 |

Credentials: three separate tokens, see `access-and-credentials.md`. Not interchangeable.

**How it works:** there is no CI. GitHub only stores source. The image is built from the local working copy, pushed to the GitLab registry, and the cluster is told to use it. GitHub is not in the deploy path.

## 2. Connect

Required after **every reboot**.

```bash
wwukube login
kubectl config use-context wwukube-prod-ms1
kubectl config set-context --current --namespace=ip-dashboard
kubectl get pods                    # must list pods
```

> **Gotcha.** An expired session reports
> `oauth2: cannot fetch token: 401 … invalid_client … MUST use 'client_secret_basic'`.
> It just means "log in again."

## 3. Pre-flight

```bash
# a) Record the rollback target — write it down
kubectl get deployment frontend \
  -o=jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'

# b) Quota headroom
kubectl describe resourcequota ip-dashboard

# c) Clean tree, no debug hacks
git status                           # working tree clean
git grep -n "TEMP LOCAL TEST ONLY"   # only hits inside log/ are OK

# d) Test locally — both cities
npx next dev                         # NOT npm run dev, see §9
```

**New `NEXT_PUBLIC_*` variable?** Add it to `.env.prod` **and commit it**. The Dockerfile does `mv .env.prod .env.local`; a missing variable is silently `undefined` in production.

```bash
# e) Git safety net
git checkout main && git pull origin main
git tag backup-main-$(date +%Y-%m-%d) && git push origin --tags
```

## 4. Get code onto `main`

```bash
git checkout main
git pull origin main
git merge <your-branch>       # "Fast-forward" = clean
git push origin main
```

Committing straight to `main` is acceptable only for small, urgent changes when nobody else is working in the repo. Note it in the session log.

## 5. Build & push

```bash
TAG=<short-descriptive-tag>    # e.g. corner-weights-5 — NEVER reuse a tag

docker build --provenance=false \
  -t registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:$TAG .

docker push \
  registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:$TAG
```

- **`--provenance=false` is mandatory.** Without it the registry rejects the push with `blob unknown to registry`.
- **Unique tags are what make rollback possible.** The backends use `:latest` and cannot be rolled back. Don't copy that.
- Login if prompted: `docker login registry.git.nrw` (GitLab user + token B).
- Success ends with `$TAG: digest: sha256:… size: …`.

## 6. Deploy

```bash
kubectl set image deployment/frontend \
  frontend=registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:$TAG

kubectl rollout status deployment/frontend    # wait for "successfully rolled out"
```

Record what's live, so the repo can answer "what is production running?":

```bash
git tag deployed-$TAG && git push origin --tags
```

Update the "Currently live" line at the top of this file.

> 🔴 **Never `kubectl apply -f` from the `deployment` branch** without checking it first.
> Its frontend manifest has no image tag; applying it would replace production with `:latest`
> while appearing to succeed. `kubectl set image` is the only supported deploy path.

## 7. Rollback

```bash
# Fastest — previous version
kubectl rollout undo deployment/frontend

# Explicit — a known-good tag
kubectl set image deployment/frontend \
  frontend=registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:<GOOD_TAG>
kubectl rollout status deployment/frontend

# Source-level
git checkout backup-main-YYYY-MM-DD      # rebuild under a NEW tag
```

Use it without hesitation.

## 8. Verify

```bash
kubectl get pods            # frontend Running, RESTARTS 0
kubectl logs -f deploy/frontend
```

In a browser, hard-refresh (Ctrl+Shift+R):
- [ ] `/muenster` loads
- [ ] `/osnabrueck` loads
- [ ] the thing you changed works
- [ ] a colleague confirms on their own machine
- [ ] **on the real iPad** for touch/layout changes — local testing can't validate these

## 9. Local development

```bash
cd ~/iip-dash_2
npx next dev        # http://localhost:3000/muenster
```

- ❌ **Never `npm run dev`** — it runs `docker compose up` and fails on backend images.
- Backend data 404s locally. Expected.
- **Touch, gesture and map behaviour cannot be tested locally** (the loading overlay covers the map; `touch-action` does nothing with a mouse).
- `ChunkLoadError` / `literal not terminated` after a reboot = corrupt cache:
  `pkill -f "next dev" && rm -rf .next && npx next dev`
- Münster and Osnabrück pages are duplicates. **Change both.**
- ⛔ Do not add `L.DomEvent.disableClickPropagation` to the weights control — it breaks the slider (see `log/`).

## 10. Quota

A frontend deploy is safe (~256Mi / 2Gi against ~16000Mi / 7Gi free).
**Never restart several deployments at once** — that caused the Feb 2026 outage. Details: `architecture.md` §8.

## 11. Failures

| Symptom | Cause | Fix |
|---|---|---|
| `blob unknown to registry` | missing `--provenance=false` | rebuild with it |
| `HTTP Basic: Access denied` on push | GitLab token B expired | new token, `docker login registry.git.nrw` |
| `git push` auth rejected | GitHub token A expired | new PAT at `github.com/settings/tokens` |
| pods `ImagePullBackOff` | deploy-token-45 expired | `access-and-credentials.md` §4C |
| `FailedCreate … exceeded quota` | namespace quota | `architecture.md` §8 |
| `invalid_client` from kubectl | session expired | `wwukube login` |
| push rejected, non-fast-forward | diverged after `--amend` | `git push --force-with-lease origin <branch>` (own branch only) |
| Dependabot warnings | known noise | ignore for deploys |
| `git commit` opens nano | no `-m` given | type message, Ctrl+O, Enter, Ctrl+X |
