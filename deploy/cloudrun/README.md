# Deploy LibreChat to Cloud Run

This directory contains the Cloud Run deployment for this fork. It is designed
for a single-user deployment with a free MongoDB Atlas M0 cluster, a GCS bucket
for uploads/images, and a Meilisearch sidecar.

## Architecture

- `librechat` Cloud Run service
  - `api`: this fork, built from `Dockerfile.multi` target `api-build`
  - `meilisearch`: sidecar on `127.0.0.1:7700`
  - `/app/uploads` and `/app/client/public/images`: GCS FUSE mounts
  - `/app/.env` and `/app/librechat.yaml`: Secret Manager volumes
  - `/app/mcp/zoho-mail`: Zoho Mail MCP server (stdio), started from `librechat.yaml`
- `librechat-admin` Cloud Run service (the admin panel image)
- MongoDB Atlas M0 for the `LibreChat` database
- Cloud Run domain mappings for the public and admin hostnames

Because the Meilisearch sidecar has no persistent disk, `reset-meili.js` clears
the MongoDB `_meiliIndex` flags on every container start. The API then rebuilds
the search index into the fresh sidecar. This is intentional; 2.5k messages
index in a few seconds.

## Prerequisites

- A GCP project with billing enabled
- `gcloud auth login`
- APIs enabled:
  `run`, `artifactregistry`, `cloudbuild`, `secretmanager`, `siteverification`,
  `iam`, `storage`, `logging`, `monitoring`
- A free MongoDB Atlas M0 cluster and a `mongodb+srv://.../LibreChat` URI.
  The database name is required; without it Mongoose connects to `test`.
- `hovland.co` verified in Google Search Console
- The `CREDS_KEY`, `CREDS_IV`, `JWT_SECRET` and `JWT_REFRESH_SECRET` values from
  the old deployment. All four are often in `/app/data/.env.temp`, not `.env`;
  copying only `CREDS_IV` is not enough.
- Run `npm run migrate:tenant-indexes` once after restoring a pre-v0.8.7
  database, before starting the API. Otherwise startup logs `Index build
  failed` for `email_1`, `messageId_1`, `conversationId_1`, and similar.

## Automated deployment

Deployment is release-based, not commit-based:

- `.github/workflows/deploy-release.yml` runs daily at 04:00 UTC. It finds the
  latest non-draft LibreChat app release (`v*`, including pre-releases), fetches
  that exact tag, copies the deployment files from `main`, and pushes a
  `release/<tag>` branch. If the tag differs from
  `.github/deployed-release`, it calls the deploy workflow.
- `.github/workflows/deploy-cloudrun.yml` is only callable by the release
  workflow. It builds the `release/<tag>` commit with Cloud Build and deploys
  it. A failed `/health` smoke test rolls traffic back to the previous
  revision.
- `.github/deployed-release` is the deployed-release state file. It currently
  records `v0.8.9-rc1`, so enabling release deployments does not roll the app
  back to that older tag. The first automatic deploy happens when a newer
  release is published.

Manual release deploy:

```sh
# Deploy a specific release
gh workflow run deploy-release.yml -R torhovland/LibreChat \
  -f tag=<release-tag> -f force=true

# Prepare the release branch without building or deploying
gh workflow run deploy-release.yml -R torhovland/LibreChat \
  -f tag=<release-tag> -f force=true -f dry_run=true
```

Only force an older tag if you intentionally want to roll back; `v0.8.9-rc1`
is 88 commits behind the current deployment.

Upstream releases are currently all marked pre-release; the workflow includes
them. Chart releases (`chart-*`) are ignored. The release tag is built exactly
as published, with this fork's `deploy/` files overlaid.

Authentication uses GitHub OIDC + Workload Identity Federation, so there are no
long-lived GCP keys in GitHub. The deploy service account is
`github-deploy@librechat-513719.iam.gserviceaccount.com`.

Database migrations are **not** automatic. If a release requires one, run it
manually per `UPGRADING.md`. The workflow only replaces the Cloud Run revision;
a successful startup with a needed migration still requires intervention.

## Build

```sh
./deploy/cloudrun/build.sh
```

The script archives the source and submits the archive explicitly. A plain
`gcloud builds submit .` drops `packages/api/tsconfig.json` because gcloud's
`.gitignore` matcher treats the legacy `api/tsconfig.json` rule as a suffix
match. `cloudbuild.yaml` runs `deploy/cloudrun/patch-build.py` first. The patch is kept
out of the tracked upstream files so daily upstream merges stay clean. If you
build with plain `docker build` instead of Cloud Build, run the patch first:

```sh
python3 deploy/cloudrun/patch-build.py
docker build -f Dockerfile.multi --target api-build -t librechat-api-base:cloudrun .
docker build -f deploy/cloudrun/Dockerfile \
  --build-arg BASE_IMAGE=librechat-api-base:cloudrun \
  -t <artifact-registry>/librechat/api:local .
```

## Deploy

```sh
export PROJECT_ID=librechat-513719
export REGION=europe-north1
export BUCKET=librechat-513719-files
export SERVICE_ACCOUNT=librechat-run@librechat-513719.iam.gserviceaccount.com
export IMAGE=europe-north1-docker.pkg.dev/librechat-513719/librechat/api:<tag>
export ADMIN_IMAGE=europe-north1-docker.pkg.dev/librechat-513719/librechat/admin-panel:latest
export DOMAIN=librechat.hovland.co

envsubst < deploy/cloudrun/service.yaml.tmpl > /tmp/librechat-service.yaml
envsubst < deploy/cloudrun/admin-service.yaml.tmpl > /tmp/librechat-admin-service.yaml

gcloud run services replace /tmp/librechat-service.yaml --region="$REGION"
gcloud run services replace /tmp/librechat-admin-service.yaml --region="$REGION"

gcloud run services add-iam-policy-binding librechat \
  --region="$REGION" --member=allUsers --role=roles/run.invoker
gcloud run services add-iam-policy-binding librechat-admin \
  --region="$REGION" --member=allUsers --role=roles/run.invoker
```

## Zoho Mail MCP

The API image includes the Zoho Mail MCP server under
`deploy/cloudrun/mcp/zoho-mail` (vendored MIT source, installed at image build).
`librechat.yaml` starts it as a stdio child process. Process-backed MCP servers
are shared by every user of the deployment, so everyone with access to this
LibreChat instance can use the same Zoho mailbox.

Credentials are **not** stored in the `librechat-env` dotenv secret. They are
separate Secret Manager secrets, injected as environment variables by
`service.yaml.tmpl`, and expanded into the server's `env` block in
`librechat.yaml`.

### 1. Create the secrets

Use the values already in `zoho-mail-mcp/.env`:

```sh
# From the LibreChat repo root, with zoho-mail-mcp as a sibling checkout.
set -a; . ../zoho-mail-mcp/.env; set +a

printf '%s' "$ZOHO_CLIENT_ID"     | gcloud secrets create zoho-mail-client-id     --data-file=- --project="$PROJECT_ID"
printf '%s' "$ZOHO_CLIENT_SECRET" | gcloud secrets create zoho-mail-client-secret --data-file=- --project="$PROJECT_ID"
printf '%s' "$ZOHO_REFRESH_TOKEN" | gcloud secrets create zoho-mail-refresh-token --data-file=- --project="$PROJECT_ID"
printf '%s' "$ZOHO_DATA_CENTER"   | gcloud secrets create zoho-mail-data-center   --data-file=- --project="$PROJECT_ID"
```

If a secret already exists, add a new version instead:
`gcloud secrets versions add <secret> --data-file=- --project="$PROJECT_ID"`.

Allow the Cloud Run runtime service account to read them:

```sh
for secret in zoho-mail-client-id zoho-mail-client-secret \
              zoho-mail-refresh-token zoho-mail-data-center; do
  gcloud secrets add-iam-policy-binding "$secret" \
    --project="$PROJECT_ID" \
    --member="serviceAccount:$SERVICE_ACCOUNT" \
    --role=roles/secretmanager.secretAccessor
done
```

### 2. Add the server to the deployed config

The production `librechat.yaml` lives in the `librechat-yaml` secret. Append the
top-level block from `deploy/cloudrun/zoho-mail-mcp.fragment.yaml`:

```sh
gcloud secrets versions access latest --secret=librechat-yaml --out-file=/tmp/librechat.yaml --project="$PROJECT_ID"
if grep -q '^mcpServers:' /tmp/librechat.yaml; then
  echo "mcpServers already exists; merge the fragment by hand"
else
  printf '\n' >> /tmp/librechat.yaml
  cat deploy/cloudrun/zoho-mail-mcp.fragment.yaml >> /tmp/librechat.yaml
fi
gcloud secrets versions add librechat-yaml --data-file=/tmp/librechat.yaml --project="$PROJECT_ID"
```

The fragment references `${ZOHO_CLIENT_ID}`, `${ZOHO_CLIENT_SECRET}`,
`${ZOHO_REFRESH_TOKEN}` and `${ZOHO_DATA_CENTER}`. Do not add a reference to an
optional variable whose secret does not exist: LibreChat passes the literal
`${NAME}` through when the variable is unset, which the MCP server then treats
as a value. `ZOHO_ACCOUNT_ID`, `ZOHO_FROM_ADDRESS` and
`ZOHO_ALLOW_PERMANENT_DELETE` are supported when you want them: create the
secret, add a `secretKeyRef` in `service.yaml.tmpl`, and add the line to the
fragment.

### 3. Deploy and verify

Deploy a new revision (release workflow, or `build.sh` plus
`gcloud run services replace`). The entrypoint copies the new yaml secret into
`/app/librechat.yaml` at container start. In the LibreChat UI, open the MCP
tools menu and `zoho-mail` should list 33 tools. A quick check from Cloud Logging
is the `zoho-mail` MCP connection at startup.

To update the vendored server, replace the files under
`deploy/cloudrun/mcp/zoho-mail` from a newer upstream commit and record the new
commit in the Dockerfile's comment.

## Domain mappings

```sh
gcloud beta run domain-mappings create \
  --service=librechat --domain=librechat.hovland.co \
  --region=europe-north1 --project=librechat-513719

gcloud beta run domain-mappings create \
  --service=librechat-admin --domain=admin.librechat.hovland.co \
  --region=europe-north1 --project=librechat-513719

gcloud beta run domain-mappings describe \
  --domain=librechat.hovland.co \
  --region=europe-north1 --project=librechat-513719 \
  --format='yaml(status.resourceRecords)'
```

Add the returned DNS records at the registrar. Managed TLS normally provisions
in about 15 minutes (up to 24 hours).

## Migrating data

1. Stop the local API (keep Mongo running):
   `docker stop LibreChat admin-panel`
2. Dump:
   ```sh
   docker exec chat-mongodb mongodump --db LibreChat --archive --gzip \
     > /tmp/librechat-final.gz
   ```
3. Restore to Atlas:
   ```sh
   docker run --rm -i -v /tmp:/backup:ro mongo:8.0.20 \
     mongorestore --uri="$ATLAS_URI" --archive=/backup/librechat-final.gz --gzip --drop
   ```
4. Mirror files:
   ```sh
   gsutil -m rsync -r -d /home/tor/projects/LibreChat-local/uploads gs://librechat-513719-files/uploads
   gsutil -m rsync -r -d /home/tor/projects/LibreChat-local/images gs://librechat-513719-files/images
   ```
5. Update the `librechat-env` secret with the real `MONGO_URI`, then roll a new
   revision so the entrypoint resets the Meili flags:
   ```sh
   gcloud secrets versions add librechat-env --data-file=production.env
   gcloud run services update librechat --region=europe-north1 \
     --update-env-vars=DATA_REVISION=$(date +%s)
   ```

## Notes

- `ALLOW_REGISTRATION=false` is set in the production env.
- `SCHEDULES_SINGLE_PROCESS=true` is set because Cloud Run is limited to one
  replica and Redis is not used.
- `ADMIN_PANEL_URL=https://admin.librechat.hovland.co` must match the admin
  service hostname for the API's same-origin check.
- Cloud Run domain mapping is a Preview feature. For production-grade TLS
  (TLS 1.2+ only, wildcard certificates), put a global external HTTPS load
  balancer in front of the services instead.
- Cold starts rebuild the Meili index; the first request after idle can take
  ~15–30 seconds.
