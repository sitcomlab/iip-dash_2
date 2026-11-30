# IP Dashboard — Access & Credentials

> 🔒 This document contains no secret values and must never contain any.
> It describes which credentials and access rights exist, who holds them, when they expire, and how they are managed.

**Last verified:** 2026-11-30

## 1. Overview

The IP Dashboard depends on three separate systems, each with its own access model:

| System | Host | Purpose |
|---|---|---|
| GitHub | `github.com` | source code |
| GitLab (git.nrw) | `gitlab.git.nrw` (web UI), `registry.git.nrw` (container registry) | container images, deploy tokens |
| Kubernetes | cluster `wwukube-prod-ms1`, namespace `ip-dashboard` | runs the service |

`gitlab.git.nrw` and `registry.git.nrw` are the same GitLab instance under two hostnames: one for the web interface, one for `docker login` / `docker push`.

The earlier ZIV GitLab (`zivgitlab.uni-muenster.de`, registry `zivgitlab.wwu.io`) is no longer in use.

**The cluster does not communicate with GitHub.** It pulls images exclusively from `registry.git.nrw`. No GitHub credential is part of the deployment path.

## 2. Credential inventory

| # | Credential | Type | Held by | Expiry | In use |
|---|---|---|---|---|---|
| A | GitHub personal access token | personal | each maintainer individually | per token | for `git push` from the command line |
| B | GitLab project access token (`ip-deployment`) | project | project | ‹date shown in GitLab› | image push |
| C1 | k8s secret `gitlab-registry-secret` (deploy token 45, `ip-access-token`) | project deploy token | project | never | ✅ image pulls for all deployments |
| C2 | k8s secret `ip-regcred-new` | personal (`alex.rump`) | Alex | — | referenced, likely ineffective (§4) |
| C3 | k8s secret `gitlab-regcred` | personal (`s.rajasirpi`) | no longer working on project | expired | not referenced |
| C4 | k8s secret `regcred` | personal (`f_nieb02`) | no longer working on project | — | not referenced; points at retired ZIV registry |
| D | TLS certificate `ipdash-certificate` | cert-manager | automated | 2027-02-08, auto-renews | ✅ |

There is currently no designated shared credential store for the project. Personal tokens are held by the individuals who created them.

## 3. GitHub

### 3.1 Repositories

| Repository | Owner account | Content |
|---|---|---|
| `sitcomlab/iip-dash_2` | `sitcomlab` organisation | frontend (Next.js) |
| `niebl/OSMBicycleInfrastructure` | personal account of Caro N. (no longer working on project) | `bikeinfra` backend |
| `Rajasirpi/IP-OSeM-Backend` | personal account of Rajasirpi (no longer working on project) | `bi-backend` (Django) |

The two backend repositories are not part of the `sitcomlab` organisation. Access to them depends on the personal accounts that own them. Local clones of both exist on the build machine at `~/IP_Backend` and `~/OSMInfrastructure`. It has not been verified that these repositories match the code running in the backend containers.

Some backend commits made by Alex were pushed under a former developer's account. Commit authorship in these repositories does not reliably reflect who made a change.

### 3.2 The `sitcomlab` organisation

Owners: **Sven H.**
The faculty's institutional fallback account (see §5.2) is a university SSO account and has no equivalent on GitHub.

### 3.3 Collaborators on `iip-dash_2`

Managed at `github.com/sitcomlab/iip-dash_2` → Settings → Collaborators and teams. Current collaborators include Alex and Luca. Invitations can be sent by e-mail address if the GitHub username is unknown.

### 3.4 Personal access tokens (A)

Used to authenticate `git push` on the command line. Classic tokens carry the prefix `ghp_` and need the scope `repo`. Each maintainer uses their own. Tokens are managed at `github.com/settings/tokens`.

- Signing in to the GitHub website (e.g. via Google) does not authenticate `git push`. The command line requires the token, entered in place of the password.
- The password prompt displays nothing while the token is pasted.
- `git config --global credential.helper store` caches the token unencrypted in `~/.git-credentials`.

Failure symptom: `git push` is rejected with an authentication error.

### 3.5 Deploy keys and submodules

No deploy keys are configured on `iip-dash_2`. Deploy keys do not expire.

`.gitmodules` references both backend repositories via SSH:

```
url = git@github.com:niebl/OSMBicycleInfrastructure.git
url = git@github.com:Rajasirpi/IP-OSeM-Backend.git
```

Without SSH access to these private repositories, submodule cloning fails. Cloning them directly over HTTPS with an account that has read access works.

## 4. Kubernetes image pull secrets

Pull secrets allow the cluster to download images from `registry.git.nrw`. Deployments `frontend`, `bi-backend` and `bikeinfra` reference both `gitlab-registry-secret` and `ip-regcred-new`. `nginx` uses the public `nginx` image from Docker Hub without a pull secret.

**C1 `gitlab-registry-secret`** — GitLab deploy token 45 (`ip-access-token`, username `gitlab+deploy-token-45`), created 2026-02-27, scopes `read_repository` and `read_registry`, no expiry. Belongs to the GitLab project rather than a person. Managed at `gitlab.git.nrw` → `uni-ms/sitcom/intelligent-pendeln/ip-deployment` → Settings → Repository → Deploy tokens.

**C2 `ip-regcred-new`** — personal credential created during the February 2026 recovery. Its registry key is `http://registry.git.nrw/` (including scheme and trailing slash), which does not match the registry hostname and is therefore unlikely to be used.

**C3 `gitlab-regcred`** — personal credential of a developer no longer working on the project. It was the pull credential before February 2026; its expiry caused the outage that month.

**C4 `regcred`** — personal credential for the retired ZIV registry.

### 4.1 How pull-secret failures appear

When a pull secret stops working, running pods are unaffected. Only newly created pods fail, with status `ImagePullBackOff`. Pods are rescheduled by the platform every few weeks without any action from the project, so a failure typically surfaces days or weeks after the underlying cause.

### 4.2 Replacing a pull secret

GitLab deploy tokens cannot be extended. Replacement means creating a new deploy token in GitLab and updating the secret in place:

```bash
read -p "Deploy token username: " DT_USER
read -s -p "Deploy token: " DT_PASS; echo

kubectl create secret docker-registry gitlab-registry-secret \
  --docker-server=registry.git.nrw \
  --docker-username="$DT_USER" \
  --docker-password="$DT_PASS" \
  --dry-run=client -o yaml | kubectl apply -f -

unset DT_PASS
```

The update takes effect on the next pod creation. Whether a secret works can be tested with a throwaway pod:

```bash
kubectl run pullcheck --restart=Never \
  --image=registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:corner-weights-4 \
  --overrides='{"spec":{"imagePullSecrets":[{"name":"gitlab-registry-secret"}],
    "containers":[{"name":"pullcheck","image":"registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/ip-dash-2:corner-weights-4",
    "command":["sleep","30"],"resources":{"limits":{"cpu":"100m","memory":"128Mi","ephemeral-storage":"1Gi"},
    "requests":{"cpu":"10m","memory":"64Mi","ephemeral-storage":"1Gi"}}}]}}'
kubectl get pod pullcheck -w      # Running = secret works
kubectl delete pod pullcheck
```

Pods already in `ImagePullBackOff` retry when deleted with `kubectl delete pod <name>`. Deployments should be handled one at a time (see `architecture.md` §8).

## 5. GitLab (git.nrw)

### 5.1 Project

`gitlab.git.nrw` → `uni-ms / sitcom / intelligent-pendeln / ip-deployment`. Its container registry path is `registry.git.nrw/uni-ms/sitcom/intelligent-pendeln/ip-deployment/`.

### 5.2 Members

| Member | Role |
|---|---|
| Alex | Maintainer |
| Luca | Maintainer |
| Geoinformatics fallback account | admin |

The fallback account is an institutional account for the geoinformatics area. It guarantees admin access to the project independently of individual staff.

### 5.3 Image push (B)

Pushing images uses `docker login registry.git.nrw` with a token holding `read_registry` and `write_registry`. Project access tokens are managed under Settings → Access tokens; personal ones under avatar → Edit profile → Access Tokens.

If the push token expires, the running service is unaffected. Only new image pushes fail, with `HTTP Basic: Access denied`.

## 6. Kubernetes cluster access

Access is granted per university SSO account and per namespace by ZIV Kubernetes support. Verified access to namespace `ip-dashboard`: **Alex, Luca**. Other authorised accounts cannot be listed from inside the namespace.

Login is required after every reboot:

```bash
wwukube login
kubectl config use-context wwukube-prod-ms1
kubectl config set-context --current --namespace=ip-dashboard
```

An expired session produces:
`oauth2: cannot fetch token: 401 … invalid_client … MUST use 'client_secret_basic'`.
This indicates an expired login, not a configuration problem.

## 7. TLS certificate (D)

Managed by cert-manager: `Certificate/ip-dashboard` → `ClusterIssuer wwuit-acme` → secret `ipdash-certificate`. Current certificate valid until 2027-02-08; renewed automatically (five renewals so far). The `Certificate` resource is part of `cluster-snapshot.yaml` and of `kubernetes/certificate.yaml` on branch `origin/deployment`.

```bash
kubectl get certificate
kubectl get secret ipdash-certificate -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -noout -subject -dates
```

## 8. Build machine

Production images are built on the faculty-assigned ThinkPad P14s Gen 2a, working copy `~/iip-dash_2`. Required tooling: Docker, `kubectl` (1.24), `wwukube`, Node 20 for local development. Personal credentials of whoever last used the machine may be cached in `~/.git-credentials` and `~/.docker/config.json`.

## 9. History

**February 2026.** The cluster pulled images with `gitlab-regcred`, a personal credential of a developer no longer on the project. It expired. At the same time, all deployments were restarted simultaneously, exceeding the namespace quota (see `architecture.md` §8). On 2026-02-27, deploy token 45 (non-expiring) was created and stored as `gitlab-registry-secret`.
