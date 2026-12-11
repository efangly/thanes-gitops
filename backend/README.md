# thanes-lims-backend on RKE2

Synced by ArgoCD (`platform/argocd/application-backend.yaml`). CI bumps the
image tag in `03-deployment.yaml` on every release.

Postgres and RustFS run outside the cluster. Redis (`06-redis.yaml`) is only for
this namespace. `05-ingress.yaml` serves `lims.siamatic.work`, and
`07-files-ingress.yaml` serves RustFS over HTTPS on `files.siamatic.work`.

## Secrets (created by hand; this repo is public, never commit values)

- `thanes-lims-secrets`: `DATABASE_URL`, `REDIS_URL`, `JWT_ACCESS_SECRET`,
  `JWT_REFRESH_SECRET`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`,
  `PARTNER_API_KEY`, `MCP_SERVICE_API_KEY`
- `thanes-lims-redis`: `REDIS_PASSWORD` (also part of `REDIS_URL`)

```sh
kubectl -n thanes-lims create secret generic thanes-lims-secrets --from-env-file=<file>
```

Migrations are run by hand before a release that needs them (backend repo,
`migrate -database "$DATABASE_URL" -path migrations up`).
