# IP Dashboard — Open Questions & To-Dos

## Open questions
- Which accounts besides Alex and Luca have access to namespace `ip-dashboard`? (only ZIV can answer)
- Is the GitLab project access token on `ip-deployment` the one used for `docker push`, and when does it expire?
- Do the backend repositories match the code running in the containers?
- Where do the seed GeoJSON files in `/app/tracks` come from?
- Were the bikeability/anonymization layers disabled deliberately?

## Access
- Add a permanent staff member (e.g. Prof. Kray) as Owner of the `sitcomlab` GitHub org
- Move `IP-OSeM-Backend` and `OSMBicycleInfrastructure` into `sitcomlab` (transfer or `git push --mirror`)
- Update `.gitmodules` to HTTPS URLs afterwards
- Replace the push token with a non-expiring `write_registry` deploy token
- Remove `ip-regcred-new` from the deployments; delete `ip-regcred-new`, `gitlab-regcred`, `regcred`
- Decide on a restricted shared credential store

## Infrastructure
- Block Django admin: uncomment the `return 404` blocks in ConfigMap `nginx-config`, restart nginx
- Back up the PVCs / seed GeoJSON files (`reclaimPolicy: Delete`, no backups)
- Pin `nginx:latest`, `node:latest`; use `npm ci`
- Set `bi-backend` `maxSurge: 1`
