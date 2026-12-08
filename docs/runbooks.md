# Runbooks

Step-by-step procedures for the recurring changes. Why things are built this way is in
[architecture.md](architecture.md); every setting made outside git, and what breaks when it is wrong, is in
[configuration-map.md](configuration-map.md). Every command below uses the owner's kubeconfig
(`~/.kube/hetzner`, over NetBird) and never prints a secret value.

Database restores are
[`clusters/hetzner/data/RESTORE.md`](../clusters/hetzner/data/RESTORE.md). After an incident, pick a
set from before it began, not the newest: the manifest checksum proves the copy, not who wrote it. The
runbook replays MySQL with `--binary-mode` and restores the custom-format Postgres dumps with
`pg_restore`, logged in as the owner role, never a superuser.

## Restore drill

Every quarter, and before any one-way door that relies on the backups or after a backup format change, run
[`RESTORE.md`](../clusters/hetzner/data/RESTORE.md) steps 1-5 on its scratch namespace for a recent production set of
each engine (`tbd-mysql`, `ziftbook-prod-postgres`). It passes when both restore and step 5's checks agree with the
manifest. Keep the row counts out of git and the PR: they show how the data grows.

After a successful drill, update the record in a PR: in [`docs/restore-drill.md`](restore-drill.md), set
`last-successful-drill: YYYY-MM-DD` to the UTC date the drill finished, and change nothing else there. The weekly
`restore-drill-probe.yml` keeps one `[restore-drill]` issue open while that line says `never` or is more than 100
days old, and closes it when the PR merges. A failed drill is a backup fault: leave the date and fix the cause.

## Follow Flux and rollouts

One GitRepository and one Kustomization, both named `flux-system`, apply all of `clusters/hetzner` from `main`.
Flux polls git every minute and re-applies at least every 10 minutes. In Argo CD terms: the Kustomization is the
only Application, `reconcile` is Sync, `suspend` is turning auto-sync off. Flux has no UI here; the CLI is the view.

```bash
export KUBECONFIG=~/.kube/hetzner

# Which commit is live: both lines show main@sha1:<merge commit>, READY True.
flux get sources git
flux get kustomizations
# Apply a merge now instead of waiting for the poll (source first, then the apply).
flux reconcile kustomization flux-system --with-source
# What the last apply changed ("Deployment/tbd-prod/scheduler configured") and any failure, newest last.
flux events --for Kustomization/flux-system
flux logs --level=error --since=1h
# Every object Flux manages (pruning removes what leaves git).
flux tree kustomization flux-system

# Rollouts: Flux only applies the manifest; it does not wait for pods (no healthChecks), so READY True can hide a
# crashing pod. Check the workload itself. tbd-prod runs on the Hetzner cluster since INFRA-175: use
# KUBECONFIG=~/.kube/hetzner for the kubectl lines below (and flux's `--context` there).
kubectl -n tbd-prod rollout status deploy/backend --timeout=5m
kubectl -n tbd-prod get deploy,pods                       # READY 2/2 (scheduler 1/1), RESTARTS 0
kubectl -n tbd-prod get events --sort-by=.lastTimestamp | tail -20
kubectl -n tbd-prod logs deploy/backend -c migrate        # init container: migrations
kubectl -n tbd-prod logs deploy/backend -f --since=10m    # app log, follow
kubectl -n tbd-prod get deploy -o jsonpath='{..image}' | tr ' ' '\n' | sort -u   # images actually running

# Hold Flux during manual work (it would revert live edits), then hand back. Resume re-applies git at once.
flux suspend kustomization flux-system
flux resume kustomization flux-system
```

Swap the namespace for `tbd-staging`, `ziftbook-staging` or `data` (StatefulSets: `kubectl -n data rollout status sts/mysql`). A
release reaches the cluster only through a PR that changes an image tag under `clusters/`; there is no image
automation.

After a change to the `data` NetworkPolicies (`clusters/hetzner/data/networkpolicy.yaml`), run what they govern
instead of waiting for the night. kube-router enforces a policy as soon as Flux applies it (open connections are
kept); a wrong egress rule shows only as a failed backup, the stale-backup alert the next morning, or a bootstrap Job
that fails on its next run.

```bash
# Backup (one more set in the bucket, as any manual run): "ok: <set>" four times, "uploaded" twelve, no "!!".
kubectl -n data create job --from=cronjob/db-backup db-backup-manual
kubectl -n data wait --for=condition=complete job/db-backup-manual --timeout=30m
kubectl -n data logs job/db-backup-manual --all-containers | grep -E '^(ok|uploaded|!!)'
kubectl -n data delete job db-backup-manual
# Staging's bootstrap Job (idempotent; production's has the same egress policy): Flux recreates it, expect Complete.
kubectl -n data delete job ziftbook-bootstrap && flux reconcile kustomization flux-system --with-source
kubectl -n data wait --for=condition=complete job/ziftbook-bootstrap --timeout=15m
# The apps still hold their database sessions: a count per login.
kubectl -n data exec mysql-0 -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot -NB -e "SHOW PROCESSLIST"' | cut -f2 | sort | uniq -c
kubectl -n data exec postgres-0 -- psql -U postgres -XAtc 'SELECT usename, count(*) FROM pg_stat_activity WHERE usename IS NOT NULL GROUP BY 1'
# Back out: hold Flux and drop the three egress policies (egress is open again); resume once the revert is on main.
flux suspend kustomization flux-system
kubectl -n data delete networkpolicy default-deny-egress db-backup ziftbook-bootstrap
```

## Promote a TBD release (staging, then production)

A TBD release reaches `tbd-staging` by itself (INFRA-91): Renovate pushes `renovate/tbd-staging-tbd-staging-images`,
CI runs on it and Renovate fast-forwards it into `main`; Flux applies it. Production is the separate `tbd images` PR.

1. After the release run's `promote` job is green, wait for the staging bump on `main`
   (`git log origin/main -3 -- clusters/*/tbd-staging`). Tick "run again" on the Dependency Dashboard to force it.
2. Check staging runs the tag: `curl -s https://dev.thebetterdecision.com/health` reports the new version.
3. Merge the `tbd images` PR for `tbd-prod` once `Kubernetes checks` is green: its step `prod tags not ahead of staging` (INFRA-89) fails while the PR's tags are newer than `tbd-staging` on its tree. Update its branch if it is behind. The bound is the lowest `tbd-staging` tag, MCP image included (INFRA-147): if mcp did not move with the release, fix the tbd promote first.
   The step `image provenance` (INFRA-107) checks every image ref the PR adds: it must be `:vX.Y.Z@sha256:<digest>` and the digest must have a build attestation from the shared `build-image` workflow, made on `main` at the commit of tag `vX.Y.Z`. Red means the ref is unpinned, has no matching attestation, or the registry or API lookup failed (a registry authorization error is the package access grant in `docs/configuration-map.md`). Do not merge past it. Versions built before attestation existed (tbd v0.302.0 and older, ziftbook v0.26.1 and older) fail it by design.
   Every app image ref under `clusters/` must carry a digest (K8S-03, `tests/test_ci_fences.py`).
4. A release broken on staging is fixed forward: do not merge the prod PR, release the fix; a newer tag replaces the PR.
5. The backend and MCP containers set `args` to the image's uvicorn command with a narrower `--forwarded-allow-ips`
   (INF-01). When a release changes that command in tbd `backend/Dockerfile` or `backend/Dockerfile.mcp`, change
   `args` in `tbd-staging/backend.yaml` and `tbd-staging/mcp.yaml` as soon as the staging bump lands, and in
   `tbd-prod/backend.yaml` in the production PR.

## Post-deploy smoke

Every push to `main` that changes `clusters/*/tbd-prod/`, `clusters/*/tbd-staging/`, `clusters/*/ziftbook-staging/` or `clusters/*/ziftbook-prod/` runs the
**Post-deploy Smoke** workflow (INFRA-114) for the namespaces it touched. It runs on GitHub, outside the cluster, and
reaches the apps through Cloudflare like a user. Per namespace:

1. **Converge:** reads the backend tag from `clusters/<cluster>/<namespace>/backend.yaml` and polls the public version
   endpoint every 15 s until it reports that version, for up to 15 minutes. TBD uses `/health`. Ziftbook uses
   `dev.ziftbook.com/api/healthz` (staging) and `app.ziftbook.com/api/healthz` (prod, INFRA-90), which goes through the frontend to the backend. The Deployments use `Recreate`,
   which removes every old pod before a new one starts, so a match means no old backend pod is serving. If the first poll already matches (the push changed
   a policy, a Secret or the frontend only), the run waits 150 s for Flux to apply the push before the next checks.
2. **Frontend:** `GET /` must return 200 three times in a row, 10 s apart. It gives up after 5 minutes without that. `tbd-staging` sits behind [Cloudflare Access](#cloudflare-access-on-tbd-staging) and checks `GET /robots.txt` (the frontend serves it, Access bypasses it) without following redirects, since a followed login redirect is a 200 page.
3. **App smoke:** TBD runs its own `scripts/smoke-test.sh`, fetched from the tbd repo at the deployed tag, once: three
   health reads, one login as the [smoke account](#tbd-smoke-account) and one authenticated read. No user data changes
   (the login adds a session and an audit row). It is never retried, so the login rate limit (10 a minute) is never
   reached. Ziftbook runs its own `scripts/smoke-test.sh` the same way, for `ziftbook-staging` and `ziftbook-prod`: two
   read-only GETs, `/api/healthz` and `/api/health/dependencies` (503 when Postgres is unreachable), no login.
   `tbd-staging` has no smoke account, so it stops after step 2: the version wait and the frontend check, no app smoke.

Any failure opens the issue `[post-deploy-smoke] <namespace>`, or comments on it if it is already open. The next full
pass closes it. The failure says which step failed:

| Verdict | Meaning | Look at |
|---|---|---|
| `never converged (live X, expected Y)` | The new backend never served: Flux did not apply, the image did not pull, the migration or the pod crashed. `live none` means the app was down | [Follow Flux and rollouts](#follow-flux-and-rollouts): `flux get kustomizations`, `kubectl -n <namespace> get pods,events` |
| `frontend GET / returned N` (`/robots.txt` for `tbd-staging`) | The backend serves, the frontend does not | `kubectl -n <namespace> get pods -l app=frontend`, its logs |
| `app smoke failed` | The app's own checks failed. The run log shows which one. Also shown when the `tbd-prod` environment secrets are missing (the script exits 2 before logging in) | The run log, then `/health/dependencies` (TBD: in the cluster only, e.g. `kubectl -n tbd-prod port-forward deploy/backend 8000`, INF-09; Ziftbook: `/api/health/dependencies`) and the backend logs |
| `could not fetch ...` | The GitHub API did not return the app's smoke script at that tag | The tag exists in the app repo, then re-run |
| `bad backend tag` | The manifest has no plain `vX.Y.Z` backend tag | The manifest |

Run it again, for example after a fix outside git: Actions > Post-deploy Smoke > Run workflow > branch `main`, choose the
namespace. `gh workflow run post-deploy-smoke.yml -f namespace=tbd-prod` does the same. Only `main` may use the
`tbd-prod` environment, so a run from another branch fails before it starts.

What it does not cover: the TBD scheduler and the Ziftbook worker have no public endpoint. They run the backend image
and tag, so a tag that does not pull still shows as `never converged`. The TBD staging MCP server (INFRA-147) runs its
own image and is not checked: look at `kubectl -n tbd-staging get pods -l app=mcp` after a bump. A GitHub Actions
outage means no smoke; the [synthetic uptime](#synthetic-uptime) check and the daily release drift probe still run.

The smoke account's credentials are the `tbd-prod` environment secrets `SMOKE_USERNAME` and `SMOKE_PASSWORD` in this
repo. Deployments from `main` only can read them. Rotating them is part of [TBD smoke account](#tbd-smoke-account).

## Backups to R2

The nightly backups go to the R2 bucket `db-backups` (`terraform/cloudflare/r2.tf`, EU jurisdiction, every object locked
for 7 days and deleted after 8). The `db-backup` Job's container `upload` encrypts each dump and grants file with gpg to
the owner's backup key (`<key>.gpg`) and uploads the manifest in plaintext, so the probe can read it without the key. It
refuses to upload at all without the public key.

Setup, once:

1. **Backup key**, on the owner's machine (set a passphrase at the prompt):

   ```sh
   gpg --quick-gen-key 'FJC database backups' future-default default never
   FPR=$(gpg --list-keys --with-colons 'FJC database backups' | awk -F: '/^fpr/{print $10; exit}')
   gpg --armor --export "$FPR" > backups.pub.asc          # public: goes into db-backup.yaml as backups.pub.asc
   gpg --armor --export-secret-keys "$FPR" > backups.sec.asc
   ```

   Store `backups.sec.asc` and its passphrase in the password manager and one offline copy, then delete the file.
   Without it no backup can be read.
2. **Token**, after the `cloudflare` apply creates the bucket: R2 > Manage API tokens > Create, name
   `db-backups-uploader`, Object Read & Write, bucket `db-backups` only, no expiry.
3. **Secret**, a new file (public SOPS key only):

   ```sh
   F=clusters/hetzner/data/backup-r2.secret.yaml
   read -r ID; read -rs SK; kubectl create secret generic backup-r2 -n data --from-literal=AWS_ACCESS_KEY_ID="$ID" \
     --from-literal=AWS_SECRET_ACCESS_KEY="$SK" --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F"; unset ID SK
   grep -cE '^ +AWS_[A-Z_]+: ENC\[' "$F"   # must print 2 (a plain ': ENC' count also matches sops' own mac line)
   ```

4. **Probe token**: R2 > Manage API tokens > Create, name `db-backups-probe`, Object Read only, bucket `db-backups`
   only, no expiry. Store it and the endpoint as secrets of the environment `backup-probe`, which only `main` may deploy
   to (each `gh secret set` prompts for the value):

   ```sh
   R=repos/fjcloudaiconsulting/cloud-infra/environments/backup-probe
   gh api -X PUT $R -F 'deployment_branch_policy[protected_branches]=false' -F 'deployment_branch_policy[custom_branch_policies]=true'
   gh api -X POST $R/deployment-branch-policies -f name=main -f type=branch
   for s in R2_PROBE_ACCESS_KEY_ID R2_PROBE_SECRET_ACCESS_KEY R2_BACKUP_ENDPOINT; do
     gh secret set $s --env backup-probe -R fjcloudaiconsulting/cloud-infra; done   # endpoint: https://<account id>.eu.r2.cloudflarestorage.com
   ```

   The freshness probe (04:17 UTC) lists the bucket with it and opens `[backup-stale]` when a set is missing, old or
   too small. A missing secret reads as "could not run", which also opens the issue.

Check after a night (`E=https://<account id>.eu.r2.cloudflarestorage.com`, a read token in the AWS env vars):
`aws s3 ls --endpoint-url "$E" s3://db-backups/ --recursive | grep "$(date -u +%Y/%m/%d)"` lists, per set, a
`.sql.gz.gpg` (or `.dump.gpg`), a `grants_*.gpg` and a `manifest_*.json`. To read one:
`gpg --decrypt <file>.gpg > <file>`, then check its sha256 against the manifest.

## Write or rotate a Kubernetes Secret

Secrets are `clusters/**/<name>.secret.yaml`, SOPS-encrypted to the cluster's age key (`.sops.yaml`). Flux decrypts
them in the cluster. Two rules decide how to work with one:

- **Encrypting a new file needs only the public key**, which is in `.sops.yaml`. This works on any laptop.
- **Editing an existing file needs the private key**, which is kept offline. Without it, `sops` fails with
  `Failed to get the data key required to decrypt the SOPS file`.

So put each value that is written or rotated on its own (an API key, a certificate) in **its own Secret file**, and
regenerate the whole file to change it. Example, a key read from a silent prompt (it stays out of shell history and
the screen):

```sh
F=clusters/hetzner/<dir>/<name>.secret.yaml   # the path must match .sops.yaml
read -rs K; printf %s "$K" | kubectl create secret generic <name> -n <namespace> \
  --from-file=<key>=/dev/stdin --dry-run=client -o yaml \
  | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F"; unset K
grep -c '<key>: ENC' "$F"   # must print 1; 0 means not encrypted: do not commit
```

Commit, push, merge. Flux applies it within a few minutes. A pod reads env at start, so after a key change run
`kubectl -n <namespace> rollout restart deploy/<name>`. To edit a multi-key Secret instead, load the offline key
first (`export SOPS_AGE_KEY_FILE=<path to the key file>`), then `sops edit <file>`.

## Ziftbook production secrets

None of these files is typed by hand. Production has its own Postgres login roles (`ziftbook_prod_app`,
`ziftbook_prod_migrate`, see `data/postgres-bootstrap-prod.yaml`), so `data/postgres-ziftbook-prod` (their passwords, read
by the bootstrap Job) and `ziftbook-prod/ziftbook` (the two connection URLs) are generated together, from fresh random
passwords, with the public key only. Run from the repo root in bash; nothing is printed except the two counts (3 each:
two values and the MAC):

```sh
set -euo pipefail
PM=$(openssl rand -hex 32); PA=$(openssl rand -hex 32); H=postgres.data.svc.cluster.local
enc() { sops encrypt --filename-override "$1" --input-type yaml --output-type yaml /dev/stdin > "$1.tmp" && mv "$1.tmp" "$1"; }
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: postgres-ziftbook-prod\n  namespace: data\ntype: Opaque\nstringData:\n  migrate-password: %s\n  app-password: %s\n' "$PM" "$PA" \
  | enc clusters/hetzner/data/postgres-ziftbook-prod.secret.yaml
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: ziftbook\n  namespace: ziftbook-prod\ntype: Opaque\nstringData:\n  database-url: postgresql+psycopg://ziftbook_prod_app:%s@%s:5432/ziftbook_prod\n  migrate-database-url: postgresql+psycopg://ziftbook_prod_migrate:%s@%s:5432/ziftbook_prod\n' "$PA" "$H" "$PM" "$H" \
  | enc clusters/hetzner/ziftbook-prod/ziftbook.secret.yaml
unset PM PA
grep -c 'ENC\[' clusters/hetzner/data/postgres-ziftbook-prod.secret.yaml clusters/hetzner/ziftbook-prod/ziftbook.secret.yaml
```

To rotate, run it again and commit both files; Flux does not rerun the bootstrap Job for a Secret change: delete it
(`kubectl -n data delete job ziftbook-prod-bootstrap`, Flux recreates it), then restart `deploy/backend` and
`deploy/worker` in `ziftbook-prod`.

The worker has a database role of its own (ZB-08, ziftbook #334): `ziftbook_worker` holds every privilege of
`ziftbook_app` plus what only background jobs may do (minting email tokens), and owns nothing. Its URL lives in its own
Secret, never in `ziftbook`: an API given it could mint tokens itself. Like the other two it is created by
`bootstrap.sql` and shared by both environments (roles are cluster-wide; the migrations hardcode the name). Production's
worker logs in as `ziftbook_prod_worker`, a member that does not inherit and sets its role to `ziftbook_worker` at
login, as the API's login role does; staging's logs in as `ziftbook_worker` itself. Two pairs of files, each pair
generated together, with the public key only; each block prints only its two counts (2 each: the value and the MAC).

Production: `data/postgres-ziftbook-prod-worker` (key `password`, read by `ziftbook-prod-bootstrap`) and
`ziftbook-prod/ziftbook-worker-database` (key `database-url`, the worker's URL):

```sh
set -euo pipefail
P=$(openssl rand -hex 32); H=postgres.data.svc.cluster.local
enc() { sops encrypt --filename-override "$1" --input-type yaml --output-type yaml /dev/stdin > "$1.tmp" && mv "$1.tmp" "$1"; }
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: postgres-ziftbook-prod-worker\n  namespace: data\ntype: Opaque\nstringData:\n  password: "%s"\n' "$P" \
  | enc clusters/hetzner/data/postgres-ziftbook-prod-worker.secret.yaml
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: ziftbook-worker-database\n  namespace: ziftbook-prod\ntype: Opaque\nstringData:\n  database-url: "postgresql+psycopg://ziftbook_prod_worker:%s@%s:5432/ziftbook_prod"\n' "$P" "$H" \
  | enc clusters/hetzner/ziftbook-prod/ziftbook-worker-database.secret.yaml
unset P
grep -c 'ENC\[' clusters/hetzner/data/postgres-ziftbook-prod-worker.secret.yaml clusters/hetzner/ziftbook-prod/ziftbook-worker-database.secret.yaml
```

The shared role's password: `data/postgres-ziftbook-worker` (key `password`) and staging's worker URL
`ziftbook-staging/ziftbook-worker-database`. Both bootstrap Jobs run `bootstrap.sql`, which sets this password, so both
read this one Secret. Nothing in production logs in with it: CONNECT on `ziftbook_prod` is taken from the shared roles.

```sh
set -euo pipefail
W=$(openssl rand -hex 32); H=postgres.data.svc.cluster.local
enc() { sops encrypt --filename-override "$1" --input-type yaml --output-type yaml /dev/stdin > "$1.tmp" && mv "$1.tmp" "$1"; }
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: postgres-ziftbook-worker\n  namespace: data\ntype: Opaque\nstringData:\n  password: "%s"\n' "$W" \
  | enc clusters/hetzner/data/postgres-ziftbook-worker.secret.yaml
printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: ziftbook-worker-database\n  namespace: ziftbook-staging\ntype: Opaque\nstringData:\n  database-url: "postgresql+psycopg://ziftbook_worker:%s@%s:5432/ziftbook"\n' "$W" "$H" \
  | enc clusters/hetzner/ziftbook-staging/ziftbook-worker-database.secret.yaml
unset W
grep -c 'ENC\[' clusters/hetzner/data/postgres-ziftbook-worker.secret.yaml clusters/hetzner/ziftbook-staging/ziftbook-worker-database.secret.yaml
```

To rotate either, run its block again, commit both files and merge. Then rerun the Job that sets the password:
production's is `ziftbook-prod-bootstrap`; for the shared role either Job will do, and `ziftbook-bootstrap` is the
staging one (`kubectl -n data delete job <name>`, Flux recreates it). Wait for `kubectl -n data get jobs` to show it
Complete, then `kubectl -n ziftbook-<env> rollout restart deploy/worker`. Until the Job has run, the database keeps the
old password, so a worker that starts in between cannot log in; it recovers on the restart.

The namespace's `ghcr-pull` is staging's credential, which only the offline key can read, so it is derived from the
staging file (owner, needs `SOPS_AGE_KEY_FILE`); it prints `1`:

```sh
set -euo pipefail
export SOPS_AGE_KEY_FILE=<path to the key file>
G=clusters/hetzner/namespaces/ziftbook-prod-ghcr-pull.secret.yaml
sops -d clusters/hetzner/namespaces/ziftbook-staging-ghcr-pull.secret.yaml \
  | sed -E 's#^( *namespace:) ziftbook-staging$#\1 ziftbook-prod#' \
  | sops encrypt --filename-override "$G" --input-type yaml --output-type yaml /dev/stdin > "$G.tmp" && mv "$G.tmp" "$G"
sops -d "$G" | grep -c 'namespace: ziftbook-prod$'
```

Until the pull secret is merged the production pods wait (`ImagePullBackOff`) and start by themselves once Flux applies it.

## Postgres admin and backup logins

The bootstrap Jobs log in as `ziftbook_admin` and the nightly Postgres dumps as `ziftbook_backup` and
`ziftbook_prod_backup`. None of them is a superuser, so no Job can set their passwords: the superuser does, over the
pod's local socket (it cannot log in over the network). On a new, empty volume Postgres creates the three logins itself at
first start, from the same Secrets. Their passwords are machine-only (nobody types them). To rotate one, regenerate its Secret file with
the public key ([Write or rotate a Kubernetes Secret](#write-or-rotate-a-kubernetes-secret), key `password`, a value
from `openssl rand -hex 32`), merge, and once Flux has applied it, set the same value in the database. The value goes
through stdin only:

```sh
S=postgres-ziftbook-admin R=ziftbook_admin   # or postgres-ziftbook-backup/ziftbook_backup, postgres-ziftbook-prod-backup/ziftbook_prod_backup
kubectl -n data get secret "$S" -o jsonpath='{.data.password}' | base64 -d \
  | { read -r P; printf "ALTER ROLE %s PASSWORD '%s';\n" "$R" "$P"; } \
  | kubectl -n data exec -i postgres-0 -- psql -U postgres -Xq -v ON_ERROR_STOP=1
```

Until then the old password stays in the database: a Job or backup that starts in between cannot log in, and succeeds on
its next run (a Job: `kubectl -n data delete job <name>`, Flux recreates it).

## Ziftbook admin TOTP key

Since v0.25.0 the backend encrypts each platform admin's TOTP secret with `ZIF_TOTP_KEY` (ZIF-71): base64 of 32 random
bytes, one per environment, in Secret `ziftbook-totp` (key `key`). Without it the API starts, logs the ERROR `totp key
unset: admin second factor unavailable`, and admin TOTP answers 503 (recovery codes still work). Both environments
have one (INFRA-195). Generated, never typed, with the public key only, in bash from the repo root; nothing is printed
except `1`. It refuses to overwrite an existing file:

```sh
env=staging   # or prod
F=clusters/hetzner/ziftbook-$env/ziftbook-totp.secret.yaml
K=$(openssl rand -base64 32) && [ ${#K} -eq 44 ] && test ! -e "$F" \
  && kubectl create secret generic ziftbook-totp -n ziftbook-$env \
       --from-file=key=<(printf %s "$K") --dry-run=client -o yaml \
  | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
  && mv "$F.tmp" "$F" && grep -cE '^ +key: ENC' "$F"
rm -f "$F.tmp"; unset K
```

Rotate only if the key leaks: a new key makes every enrolled second factor unreadable, so each admin enrols again
(recovery codes still sign in). The SOPS file in git is the backup, readable with the age key like the database
credentials; the live Secret in the namespace is a second copy. Only the backend reads it: the worker and the admin
CLI (`python -m app.admin enrol`) do not.

## Ziftbook rate-limit key

From the security release (v0.31.0, ziftbook #333, ZB-25) the API and the worker store every rate-limit key, an email
or an IP, as its HMAC-SHA256 under `ZIF_RATE_LIMIT_KEY`, so the `rate_limits` table holds no addresses (the worker's
per-recipient email limits too). One value per environment, base64 of 32 random bytes (44 characters; the app needs 32),
in Secret `ziftbook-rate-limit` (key `rate-limit-key`), read by `deploy/backend` and `deploy/worker`. Unset or shorter,
both keep the plain form and log a WARNING at start (`rate_limit_key` in the `api started` and `worker started` lines
says `set` when it is used). Earlier releases ignore it. Generated, never typed, with the public key only, in bash from
the repo root; nothing is printed except `1`. It refuses to overwrite an existing file:

```sh
env=staging   # or prod
F=clusters/hetzner/ziftbook-$env/ziftbook-rate-limit.secret.yaml
K=$(openssl rand -base64 32) && [ ${#K} -eq 44 ] && test ! -e "$F" \
  && printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: ziftbook-rate-limit\n  namespace: ziftbook-%s\ntype: Opaque\nstringData:\n  rate-limit-key: "%s"\n' "$env" "$K" \
  | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
  && mv "$F.tmp" "$F" && grep -cE '^ +rate-limit-key: ENC' "$F"
rm -f "$F.tmp"; unset K
```

Rotate it only if it leaks: `git rm` the file, run the block again, merge, then
`kubectl -n ziftbook-<env> rollout restart deploy/backend deploy/worker` (env is read at start; restart both together so
the two never count under different keys). Setting or changing the key changes every stored key, so every counter
restarts once: each limit starts again from zero, and the old rows are never matched again. The first release that
reads the key does the same once.

## Ziftbook first-run setup (production)

A Ziftbook database with no user redirects every page to `/setup` and refuses sign-up (409 `setup_required`), and the
backend logs the ERROR `setup token unset: first-run setup refused` while it has no token (ZIF-70, since v0.25.0).
`/setup` creates the first platform admin once, against `ZIF_SETUP_TOKEN` (backend only, Secret `ziftbook-setup`, key
`token`, at least 32 characters; shorter counts as unset). It works only while there is no user, so the token is
single-use; staging is already set up, and so is production (ZIF-217): its `backend.yaml` no longer has the env, so a
repeat on an empty database starts by adding it back (step 1; tests/test_ziftbook_manifests.py forbids it, lift that while setting up).

1. Write the Secret on a branch, generated, never typed, with the public key only, in bash from the repo root. Nothing
   is printed except `1`; it refuses to overwrite an existing file. The same PR adds `ZIF_SETUP_TOKEN` to the `backend`
   container of `ziftbook-prod/backend.yaml` (`secretKeyRef` name `ziftbook-setup`, key `token`, `optional: true`). Open the PR and merge it. The backend reads the
   token at start: if the Secret arrives without a manifest change, `kubectl -n ziftbook-prod rollout restart deploy/backend`:

   ```sh
   F=clusters/hetzner/ziftbook-prod/ziftbook-setup.secret.yaml
   T=$(openssl rand -base64 32) && [ ${#T} -eq 44 ] && test ! -e "$F" \
     && kubectl create secret generic ziftbook-setup -n ziftbook-prod \
          --from-file=token=<(printf %s "$T") --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
     && mv "$F.tmp" "$F" && grep -cE '^ +token: ENC' "$F"
   rm -f "$F.tmp"; unset T
   ```

2. After the rollout, check `kubectl -n ziftbook-prod logs -l app=backend -c backend --tail=-1 | grep -c 'setup token unset'`
   prints `0` on the new pods. Then put the token on the clipboard without showing it, open https://app.ziftbook.com/setup,
   paste it and create the admin account (email, name, password; TOTP enrolment follows, it uses `ziftbook-totp`):

   ```sh
   kubectl -n ziftbook-prod get secret ziftbook-setup -o jsonpath='{.data.token}' | base64 -d | pbcopy
   ```

3. Delete `clusters/hetzner/ziftbook-prod/ziftbook-setup.secret.yaml` and the `ZIF_SETUP_TOKEN` env in a PR (the env
   change rolls the backend, so no pod keeps the token). Flux prunes the Secret.

## MySQL database per app environment

Each app environment gets its own database and user in the shared MySQL (`data/mysql-0`), with grants on that
database only. The image creates `tbd` and `tbd_app` on an empty volume only, so any later database is created by
hand as root, which can log in only over the pod's socket. The SQL is additive and idempotent: a rerun creates
nothing twice and resets the password and connection cap. TBD staging (INFRA-67) is the example; for another
environment change the names, the cap and the Secret.

The password is the one in the app's `database-url` (hex, so it needs no escaping). Read it from the SOPS file with
the offline key loaded, or after the merge from the cluster
(`kubectl -n tbd-staging get secret tbd -o jsonpath='{.data.database-url}' | base64 -d` in place of the `sops` call).
Run from the repo root in bash or zsh (no comments inside the commands: an interactive zsh does not treat `#` as
one). The first block prints `exit 0` and nothing else; `exit 1` alone means no password was extracted and nothing ran.

```sh
PW=$(sops -d --extract '["stringData"]["database-url"]' clusters/hetzner/tbd-staging/tbd.secret.yaml \
  | sed -E 's#^mysql\+aiomysql://tbd_staging:([0-9a-f]+)@.*#\1#')
[[ $PW =~ ^[0-9a-f]{64}$ ]] && sed "s/@PW@/$PW/g" <<'SQL' | kubectl -n data exec -i mysql-0 -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mysql -uroot'
CREATE DATABASE IF NOT EXISTS tbd_staging;
CREATE USER IF NOT EXISTS 'tbd_staging'@'%' IDENTIFIED BY '@PW@';
ALTER USER 'tbd_staging'@'%' IDENTIFIED BY '@PW@' WITH MAX_USER_CONNECTIONS 30;
GRANT ALL PRIVILEGES ON tbd_staging.* TO 'tbd_staging'@'%';
SQL
echo "exit $?"; unset PW
kubectl -n data exec mysql-0 -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot -N -r -e "SHOW GRANTS FOR tbd_staging"'
```

The check prints exactly:

```text
GRANT USAGE ON *.* TO `tbd_staging`@`%`
GRANT ALL PRIVILEGES ON `tbd_staging`.* TO `tbd_staging`@`%`
```

In a database grant `_` is still a (deprecated) wildcard, so `tbd_staging` also matches `tbd` + any one character +
`staging`: no other database has such a name. It is left unescaped on purpose: the nightly grants dump would double an
escaping backslash, and the replayed grant would name a different database. The password reaches
`mysql` on stdin, so it is never on a command line in the pod (locally it is briefly in `sed`'s). The cap (30) keeps staging from
using up `max_connections` (120) that production needs: production's pools hold up to 87 (3 pods × 29), plus 1 for the
dump job. Staging's backend (pool 5 + 10, plus the rate-limit and session engines at 1 + 1 each, all from env: 19)
and mcp (pool 1 + 1 and rate-limit engine 1 + 1: 4, `tbd-staging/mcp.yaml`) add up to 23 at full pools, so under load
staging stays under its cap and never reaches production's (INFRA-194; `MySqlConnectionBudget` in `tests/test_tbd_manifests.py` fails when
pools, cap or `max_connections` drift apart). The cap is also in `init.sql` in `data/mysql.yaml`, which MySQL runs at every start, so a cap
changed there in git applies at the next MySQL restart; keep it equal to the one above (the test checks). To apply it
sooner without a restart, run `ALTER USER 'tbd_staging'@'%' WITH MAX_USER_CONNECTIONS 30;` as root. Nothing here touches `tbd` or its users, and the MySQL pod
does not restart. The nightly grants dump includes the new user, so a restore brings it back.

**First account.** TBD makes the first user of an empty database a superadmin with a verified email, and skips the
captcha for it. Register it yourself before the hostname is reachable (before approving the `cloudflare` apply that
adds the record), through a port-forward. Never empty the database while the host is live: remove the IngressRoute
in git first, register again, then restore it.
The three `read` lines take the username, the email and the password (silent); the `curl` prints `201`.

```sh
kubectl -n tbd-staging port-forward svc/backend 18000:8000 &
read -r U
read -r E
read -rs P
P="$P" jq -n --arg u "$U" --arg e "$E" '{username:$u,email:$e,password:env.P}' \
  | curl -s -o /dev/null -w '%{http_code}\n' -H 'content-type: application/json' --data @- http://127.0.0.1:18000/api/v1/auth/register
unset P; kill %1
```

## Add a public hostname for an app

Traffic path: Cloudflare (proxied), then the Cloudflare Tunnel `hetzner-k3s` (`cloudflared` in `clusters/hetzner/cloudflared`), then the app Service.

1. **DNS:** add a proxied CNAME to `<tunnel id>.cfargotunnel.com` in [`terraform/cloudflare/main.tf`](../terraform/cloudflare/main.tf) (the TBD `app` and `dev` records are entries of one map there; Ziftbook's are separate resources, copy the one for your zone).
2. **Route:** the hostname -> Service rule lives in the tunnel config in [`terraform/cloudflare/tunnel.tf`](../terraform/cloudflare/tunnel.tf); `cloudflared` only runs it.
3. **Also:** a staging `dev.*` host needs a Cloudflare Access app ([`terraform/cloudflare/access.tf`](../terraform/cloudflare/access.tf), INFRA-117) or it is public; a new zone must join `local.app_zones` in `main.tf` (zone settings and rate limit) and get a policy in [`terraform/cloudflare-tokens/main.tf`](../terraform/cloudflare-tokens/main.tf) first, or the `cloudflare` apply fails; the app namespace's NetworkPolicy must admit the `cloudflared` namespace (model: `clusters/hetzner/tbd-prod/networkpolicy.yaml`); and a route to a Service that is new to the tunnel needs an egress rule for its pods and port in the `cloudflared` NetworkPolicy ([`clusters/hetzner/cloudflared/cloudflared.yaml`](../clusters/hetzner/cloudflared/cloudflared.yaml)), in the same PR (`tests/test_network_policies.py` fails until it has one). Approve the `cloudflare` apply only once Flux has applied that policy (`kubectl -n cloudflared get networkpolicy cloudflared -o yaml`), or the route answers 502 meanwhile.
   A proxied hostname uses Cloudflare's edge certificate, which the zone's CAA already allows. A DNS-only hostname whose service brings its own certificate needs that CA in `caa_issuers` in [`terraform/cloudflare/dns_security.tf`](../terraform/cloudflare/dns_security.tf) (INFRA-231), unless its CNAME target publishes its own CAA. A new zone in `app_zones` also gets DNSSEC and CAA there and needs its name in `caa_zone_names`, or the plan fails.
4. **Check** after the `cloudflare` workspace apply: `curl -sI https://<host> | head -1`.

## Mail (Mailgun)

Every app sends through the Mailgun HTTP API with the official SDK (`mailgun-python`), in the EU region. No SMTP,
and no in-cluster mail server.

| Environment | Sending domain | DNS |
|---|---|---|
| Every dev/staging environment of every app | `m.fjconsulting.dev`, shared | `fjdev_mail` in `terraform/cloudflare` |
| Production | `m.<appdomain>`, one per app (TBD: `m.thebetterdecision.com`; Ziftbook: `m.ziftbook.com`, created 2026-10-06, wired in `ziftbook-prod/worker.yaml`, INFRA-139) | the app zone's records in `terraform/cloudflare` |

Each environment has its **own sending key**: send-only, scoped to the domain, and revoked on its own if it leaks.
A domain's record set is MX `mxa`/`mxb.eu.mailgun.org`, SPF `include:mailgun.org`, DKIM TXT, DMARC with Mailgun
reporting, and the tracking CNAME `email.m` to `eu.mailgun.org`.

**Add a dev environment** (for example TBD staging). The domain already exists, so only two steps are needed:

1. Mailgun > Sending > Domains > `m.fjconsulting.dev` > Sending API keys > Add sending key, with the environment
   name as the description.
2. Write the key to a new Secret `<app>-mailgun` (key `api-key`) in the environment's namespace, as in the Secret
   section. Then wire the app's env to it, with the app's own setting names: Ziftbook uses `ZIF_MAILGUN_DOMAIN`,
   `ZIF_MAILGUN_REGION` (eu) and `ZIF_MAILGUN_API_KEY` from `secretKeyRef ziftbook-mailgun/api-key` (see
   [`clusters/hetzner/ziftbook-staging/worker.yaml`](../clusters/hetzner/ziftbook-staging/worker.yaml)).

**Add a production domain:**

1. Add the domain in Mailgun (EU).
2. Copy its records into `terraform/cloudflare` (the TBD block is the model).
3. Merge and apply, then verify the domain in Mailgun.

If Mailgun's "automatic setup" for Cloudflare was used instead, the records already exist outside Terraform. Adopt
them with `import` blocks (id `<zone_id>/<record_id>`, from the Cloudflare API) rather than deleting them, as
INFRA-47 did. Once the apply has adopted them, remove the blocks in a follow-up PR (its plan must show no changes).

The domain `m.fjconsulting.dev` is shared, so Mailgun webhooks on it deliver every dev app's events to every
registered URL. Each app tags its messages and ignores events for messages it did not send.

**Check:**

```sh
# Use DoH: local dig can be intercepted (NetBird DNS) and answer empty even when the records exist.
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=m.fjconsulting.dev&type=MX'   # mxa/mxb.eu.mailgun.org
kubectl -n <namespace> exec deploy/<name> -- sh -c 'test -n "$<APP>_MAILGUN_API_KEY" && echo set'
```

Then check that the Mailgun dashboard shows the domain as verified. A lookup made before the records existed is
cached as "no record" for up to 30 minutes (the zone's SOA minimum), so Mailgun can show MX unverified for that
long after the apply. Press Verify again later; nothing needs changing.

## Ziftbook worker heartbeat (Healthchecks.io)

The Ziftbook worker GETs a Healthchecks.io ping URL after every good loop, about every 30 s plus the time it spends on
due jobs (ZIF-21). A loop that fails (Postgres down, a failing prune or sweep) sends no ping, so the check alerts on
a worker that runs but cannot work, not only on a dead one. A failed ping logs one WARNING `healthcheck ping failed`
and the worker carries on. One check per environment, in the owner's Healthchecks.io account:

1. Healthchecks.io > Add Check, name `ziftbook-staging-worker` or `ziftbook-prod-worker`, Simple schedule, period
   1 minute, grace 5 minutes. A rollout or a long batch of jobs leaves a gap of a minute or two; the grace absorbs it.
   Alerts go to the account's integrations (email by default).
2. Copy the check's full ping URL (with `https://`; the worker cannot ping without the scheme) into
   Secret `ziftbook-healthcheck`, key `url`, as in
   [Write or rotate a Kubernetes Secret](#write-or-rotate-a-kubernetes-secret), with
   `F=clusters/hetzner/ziftbook-<env>/ziftbook-healthcheck.secret.yaml`. The URL is the credential: whoever has it
   can keep the check green, so it never goes in plain text.
3. After Flux applies it, `kubectl -n ziftbook-<env> rollout restart deploy/worker` (env is read at start). The
   check turns up within a minute.

The variable is optional in `worker.yaml`: without the Secret the worker runs and sends nothing, and nothing says so,
so a check that stays "new" means the Secret is missing. Rotate: a check's ping URL cannot be changed, so create a
new check with the same settings, redo steps 2 and 3, then delete the old check.

Alert drill (staging). Suspend Flux first: its reconcile (every 10 minutes, and on every merge) restores
`replicas: 1` and can land before the alert does.

```sh
export KUBECONFIG=~/.kube/hetzner
flux suspend kustomization flux-system
kubectl -n ziftbook-staging scale deploy/worker --replicas=0
# wait for the alert: period plus grace, about 6 minutes
flux resume kustomization flux-system   # re-applies git at once, replicas back to 1
```

The check recovers at the worker's first ping, a minute or so after the pod starts.

## R2 for Ziftbook photos

Service photos (ZIF-133) live in Cloudflare R2, EU jurisdiction, two buckets per environment, all in
`terraform/cloudflare/r2.tf`:

| Bucket | Access | Rules |
|---|---|---|
| `ziftbook-uploads-<env>` | private; the browser PUTs with a presigned URL | CORS `PUT` from `https://dev.ziftbook.com` (staging) or `https://app.ziftbook.com` (prod), header `content-type`; every object expires after 1 day |
| `ziftbook-media-<env>` | public read on `img-dev.ziftbook.com` (staging) or `img.ziftbook.com` (prod) only | none; the app sets `Cache-Control` on upload |

The S3 endpoint of an EU bucket is `https://<account id>.eu.r2.cloudflarestorage.com`, set as
`ZIF_S3_ENDPOINT` on backend and worker (the `.eu` matters: the default endpoint does not see these buckets). The web
has it too, with `ZIF_MEDIA_URL`, only for its Content-Security-Policy (ZB-12): keep the three in step.
Bucket names and the jurisdiction are fixed at creation.

One-time owner steps, in this order:

1. Cloudflare dashboard > R2 Object Storage: enable R2 on the account (it asks for a payment method even on the
   free tier). The `cloudflare` workspace token needs "Workers R2 Storage Write" (`terraform/cloudflare-tokens`)
   applied too; without either, the plan passes and the `cloudflare` apply fails on every R2 resource. Then approve
   the `cloudflare` apply that creates the buckets.
2. R2 > Manage API tokens > Create Account API token, once per environment: name `ziftbook-<env>-storage`,
   permission **Object Read & Write**, "Apply to specific buckets only" with that environment's two buckets, TTL
   forever (or a rotation date you will keep). The secret is shown once.
3. Write both keys straight into Secret `ziftbook-storage` (keys `access-key-id`, `secret-access-key`), from silent
   prompts, in bash from the repo root. It prints `2`; anything else, or nothing, means the file was not written:

   ```sh
   env=staging   # then prod
   F=clusters/hetzner/ziftbook-$env/ziftbook-storage.secret.yaml
   printf 'Access Key ID: '; read -rs A; echo; printf 'Secret Access Key: '; read -rs S; echo
   kubectl create secret generic ziftbook-storage -n ziftbook-$env \
     --from-file=access-key-id=<(printf %s "$A") --from-file=secret-access-key=<(printf %s "$S") \
     --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
     && mv "$F.tmp" "$F" && grep -cE '^ +(access-key-id|secret-access-key): ENC' "$F"
   rm -f "$F.tmp"; unset A S
   ```

Rotate: create a new token, redo step 3, merge, `kubectl -n ziftbook-<env> rollout restart deploy/backend
deploy/worker`, then delete the old token. Until the Secret exists, uploads answer 503 and nothing else
breaks.

## Ziftbook erasure ledger

Ziftbook records every erasure (ZIF-58) outside its database, so a restored backup can be erased again with
`python -m app.ledger reapply`. One private bucket per environment, `ziftbook-ledger-staging` and
`ziftbook-ledger-prod`, EU jurisdiction, in `terraform/cloudflare/r2.tf` (INFRA-267): no CORS, no custom domain, r2.dev
off. Objects under `erasures/` are locked for 14 days (no overwrite, no delete) and deleted after 15. The lock must be
at least the backups' retention (deleted after 8 days, the backup bucket in the same file):
`tests/test_erasure_ledger.py` fails otherwise. If backup retention grows, raise the lock first.

| Pod | Ledger env | R2 key |
|---|---|---|
| worker | `ZIF_S3_ENDPOINT`, `ZIF_ERASURE_LEDGER_BUCKET`, `ZIF_ERASURE_LEDGER_ACCESS_KEY_ID`, `ZIF_ERASURE_LEDGER_SECRET_ACCESS_KEY` | `ziftbook-<env>-ledger-worker`, Object Read & Write (it reads before each write, so a write-only key fails every job) |
| reapply (short-lived, migrations image, only after a restore) | `ZIF_MIGRATE_DATABASE_URL`, `ZIF_APP_URL`, the four above | `ziftbook-<env>-ledger-operator`, Object Read only |
| API | `ZIF_ERASURE_LEDGER_BUCKET` only (without it, erasure answers 503) | none, ever |

The photo key (`ziftbook-storage`) is never scoped to a ledger bucket, and neither ledger key is mounted on the API.
The endpoint is the photos' `.eu` one. Without the worker's settings, its `erasure.ledger` jobs give up and it logs
`erasure ledger unset` as an ERROR; erasures still commit, and `python -m app.ledger backfill` queues the missing
entries once it is fixed. Alert `ZiftbookErasureLedger` ([Ziftbook app alerts](#ziftbook-app-alerts)) fires on that
and on the other ledger ERROR lines.

One-time owner steps, per environment, staging first:

1. Approve the `cloudflare` apply that creates the buckets, the lock and the lifecycle (the workspace token already
   has "Workers R2 Storage Write").
2. Approve the `cloudflare-tokens` apply that makes the worker tokens `ziftbook-<env>-ledger-worker` (both
   environments at once): Object Read & Write on that environment's ledger bucket only.
3. Write the worker's keys straight from the Terraform output into Secret `ziftbook-ledger-worker` (keys
   `access-key-id`, `secret-access-key`), on a laptop logged in to HCP Terraform (`terraform login`), in bash from the
   repo root. Nothing is printed but the count, `2`; anything else, or nothing, means the file was not written:

   ```sh
   env=staging   # then prod
   F=clusters/hetzner/ziftbook-$env/ziftbook-ledger-worker.secret.yaml
   terraform -chdir=terraform/cloudflare-tokens init -input=false >/dev/null
   K=$(terraform -chdir=terraform/cloudflare-tokens output -json ziftbook_ledger_worker_keys)
   kubectl create secret generic ziftbook-ledger-worker -n ziftbook-$env \
     --from-file=access-key-id=<(jq -j --arg e $env '.[$e].access_key_id' <<<"$K") \
     --from-file=secret-access-key=<(jq -j --arg e $env '.[$e].secret_access_key' <<<"$K") \
     --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
     && mv "$F.tmp" "$F" && grep -cE '^ +(access-key-id|secret-access-key): ENC' "$F"
   rm -f "$F.tmp"; unset K
   ```

   The manifest PR wires it in.
4. The operator key is made only when a reapply is needed, and deleted after it: R2 > Manage API tokens > Create
   Account API token, `ziftbook-<env>-ledger-operator`, **Object Read**, "Apply to specific buckets only" with
   `ziftbook-ledger-<env>` alone. Write it into Secret `ziftbook-ledger-operator` with the command of
   [R2 for Ziftbook photos](#r2-for-ziftbook-photos) step 3, `ziftbook-storage` replaced by that name in both places.
5. Staging only, before its manifests merge: check the bucket with the AWS CLI. `E=https://<account id>.eu.r2.cloudflarestorage.com`,
   `b=ziftbook-ledger-staging`, `AWS_REGION=auto`, and the key named in each comment exported as
   `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`:

   ```sh
   echo probe > /tmp/p; k=erasures/infra-267-probe
   aws s3api put-object --endpoint-url $E --bucket $b --key $k --body /tmp/p --if-none-match '*'   # worker key: OK
   aws s3api put-object --endpoint-url $E --bucket $b --key $k --body /tmp/p --if-none-match '*'   # worker key: refused (locked)
   aws s3api put-object --endpoint-url $E --bucket $b --key $k --body /tmp/p                       # worker key: refused (locked)
   aws s3api delete-object --endpoint-url $E --bucket $b --key $k                                  # worker key: refused (locked)
   aws s3api get-object --endpoint-url $E --bucket $b --key $k /dev/null                           # worker key: OK
   aws s3api get-object --endpoint-url $E --bucket ziftbook-ledger-prod --key $k /dev/null         # worker key: 403
   aws s3api head-object --endpoint-url $E --bucket $b --key $k                                    # photo key: 403
   rm /tmp/p
   ```

   R2 checks the lock before the condition, so the second write answers ObjectLockedByBucketPolicy, not 412; the worker
   treats any refused write for a key that is there as written.

   The probe is not an erasure and stays until the lifecycle removes it (15 days): a staging reapply in that window
   refuses it (`ledger entry refused`) unless run with `--skip-key` for it.

The first time an operator key exists, check it the same way: `get-object` OK, `put-object` 403.

Rotate the worker key: HCP Terraform > `cloudflare-tokens` > New run > Plan and apply, "Replace resources" set to
`cloudflare_account_token.ziftbook_ledger_worker["<env>"]`, then step 3, merge, and
`kubectl -n ziftbook-<env> rollout restart deploy/worker`. The old key stops working when the apply ends, so ledger jobs
fail until the restart; `python -m app.ledger backfill` queues what they missed. An operator key is not rotated: it is
deleted after its reapply.

## Ziftbook Turnstile (public bookings)

The Ziftbook API refuses every public booking (403) while it has no Turnstile secret, and logs ERROR `turnstile
secret unset: public bookings refused` at start (ZIF-116, fail closed). One widget per environment, outside Terraform like
TBD's:

1. Cloudflare dashboard > Turnstile > Add widget: name `ziftbook-staging`, hostname `dev.ziftbook.com` (prod:
   `ziftbook-prod`, `app.ziftbook.com`), mode Managed, no pre-clearance. Note its site key and secret key.
2. Write both into Secret `ziftbook-turnstile` (keys `site-key`, `secret`) from silent prompts, in bash from the
   repo root. It prints `2`; anything else, or nothing, means the file was not written:

   ```sh
   env=staging   # then prod
   F=clusters/hetzner/ziftbook-$env/ziftbook-turnstile.secret.yaml
   printf 'Site key: '; read -rs K; echo; printf 'Secret key: '; read -rs S; echo
   kubectl create secret generic ziftbook-turnstile -n ziftbook-$env \
     --from-file=site-key=<(printf %s "$K") --from-file=secret=<(printf %s "$S") \
     --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
     && mv "$F.tmp" "$F" && grep -cE '^ +(site-key|secret): ENC' "$F"
   rm -f "$F.tmp"; unset K S
   ```

3. After the merge, `kubectl -n ziftbook-<env> rollout restart deploy/backend deploy/frontend` if the pods started
   before Flux applied the Secret (env is read at start). Check: the backend's `api started` line says
   `"turnstile": "on"` and the ERROR line is gone; then book once on the public page.

Rotate: Turnstile > the widget > Rotate secret key, then steps 2 and 3; the restart is required, since the pods
keep the old secret until they restart.

## Ziftbook Stripe (payments)

Ziftbook takes payments through Stripe Connect (ZIF-158). The keys are optional in `backend.yaml` (all three) and
`worker.yaml` (the secret key only): without them payments are off and the app runs normally. Staging uses Stripe
sandbox keys; production gets live keys at go-live, in its own namespace.

1. Stripe dashboard, in the sandbox: Developers > API keys gives the secret key (`sk_test_...`) and the publishable key
   (`pk_test_...`). Developers > Webhooks > Add endpoint: URL `https://dev.ziftbook.com/api/stripe/webhook` (prod:
   `https://app.ziftbook.com/api/stripe/webhook`), events as the Ziftbook ZIF-158 setup lists them; then reveal its
   signing secret (`whsec_...`).
2. Write the three into Secret `ziftbook-stripe` (keys `secret-key`, `webhook-secret`, `publishable-key`) from silent
   prompts, in bash from the repo root. It prints `3`; anything else, or nothing, means the file was not written:

   ```sh
   env=staging   # prod only after its manifests get these refs (go-live), with the live keys
   F=clusters/hetzner/ziftbook-$env/ziftbook-stripe.secret.yaml
   printf 'Secret key: '; read -rs K; echo; printf 'Webhook signing secret: '; read -rs W; echo
   printf 'Publishable key: '; read -rs P; echo
   kubectl create secret generic ziftbook-stripe -n ziftbook-$env \
     --from-file=secret-key=<(printf %s "$K") --from-file=webhook-secret=<(printf %s "$W") \
     --from-file=publishable-key=<(printf %s "$P") --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F.tmp" \
     && mv "$F.tmp" "$F" && grep -cE '^ +(secret-key|webhook-secret|publishable-key): ENC' "$F"
   rm -f "$F.tmp"; unset K W P
   ```

3. Commit the file on a branch, open a PR, merge. After Flux applies it, `kubectl -n ziftbook-<env> rollout restart
   deploy/backend deploy/worker` (env is read at start). Check: Stripe > the webhook endpoint > Send test event
   answers 2xx.

Edge: Stripe's POSTs must reach the app unchallenged, so keep bot and WAF rules off this path. The body limit that
applies is the app's (256 KiB on this route). Rotate: Stripe > roll the key (or the endpoint's signing secret), then steps 2 and 3.

## TBD smoke account

TBD's post-deploy smoke test logs in as a dedicated production user. Its credentials live in the SOPS Secret
`tbd-prod/tbd-smoke` and in this repo's `tbd-prod` environment secrets (used by the [post-deploy smoke](#post-deploy-smoke)),
kept equal. Account controls, the manual run and the rotation procedure: owner private ops notes.

## Cloudflare Access on TBD staging

`dev.thebetterdecision.com` needs a login (INFRA-117): Cloudflare Access, email one-time PIN, allow-list = the owner
(`local.access_allow_emails` in `terraform/cloudflare/access.tf`), 24 h session. Only `GET /health` and `GET /robots.txt`
are open, for the [post-deploy smoke](#post-deploy-smoke), plus what an MCP client calls without a browser
(INFRA-147): `/mcp`, the two `/.well-known/oauth-*` documents (subpaths included), `/api/v1/oauth/register` and
`/api/v1/oauth/token`. The consent page `/oauth/authorize` and the API calls it makes (`/api/v1/oauth/authorize`,
`.../authorize/context`) stay behind Access: the browser gets the PIN prompt, then the app login and step-up. Staging
is therefore not indexable. Every other path, `/api`
included, needs the session cookie; the frontend and API share the host, so the browser carries it. Google SSO is off
on staging, so there is no external callback to break. Staging mail links open only in a browser that has logged in.

**Prerequisites (owner, once):** Zero Trust on the account (Free plan, team name) and the One-time PIN login method
on. Terraform cannot do these: until then `cloudflare` plans fail with `access.api.error.not_enabled`.

**Apply order:** merge, apply `cloudflare-tokens` (adds the account-scoped "Access: Apps and Policies Write" to the
`cloudflare` workspace token), then apply `cloudflare`. The smoke's `/robots.txt` check answers 200 before and after,
so the order never breaks it.

**Add an allowed address:** append it to `access_allow_emails`, PR, apply. **Check:** `curl -sI https://dev.thebetterdecision.com/`
answers 302 to `*.cloudflareaccess.com`; `/health` and `/robots.txt` answer 200; `/api/` answers 302.
MCP paths: `curl -s https://dev.thebetterdecision.com/.well-known/oauth-protected-resource/mcp` returns the backend's
JSON, `curl -s -o /dev/null -w '%{http_code}\n' -X POST https://dev.thebetterdecision.com/mcp` answers 401 from the MCP
server (not 302), `curl -s -d '' https://dev.thebetterdecision.com/api/v1/oauth/token` answers 400 `invalid_request`
(not 302; `-d ''` sends `Content-Length: 0`, a bare `-X POST` sends no length and gets the body rule's 403), and
`/api/v1/auth/me` and `/api/v1/oauth/authorize/context` still answer 302.
**Lockout:** applications edited in the dashboard are drift that the next apply reverts; to open staging again, remove
`cloudflare_zero_trust_access_application.tbd_staging` in a PR.

## Cloudflare API tokens

Every account-owned Cloudflare token is in [`terraform/cloudflare-tokens`](../terraform/cloudflare-tokens/main.tf)
(INFRA-133), applied by workspace `cloudflare-tokens` after approval like every other stack. The workspace runs with
the bootstrap token (Account API Tokens: Edit), the only token made by hand and the only one it does not manage.

- **Change a scope:** edit the token's policies in a PR. The plan shows the policy diff; the apply updates the token in
  place and its value does not change, so no consumer needs touching. Keep one key per level in every `resources`
  object (one policy per zone): the provider compares the API's bytes, and a two-key object can come back reordered
  and fail the apply. Permission group ids: `GET /accounts/<id>/tokens/permission_groups` with the bootstrap token.
- **New token for a consumer Terraform can write** (an HCP Terraform variable today): add a
  `cloudflare_account_token` with `create_before_destroy` and the consumer resource reading its `.value`, as
  `cloudflare_workspace` does. Its value then never passes through a person.
- **App CI deploy token** (a per-Worker Editor whose consumer is a GitHub environment secret, e.g. `carol-nails-bar
  deploy`): the Worker must exist first (its script tag is in the policy: `GET /accounts/<id>/workers/scripts`). After
  the apply, on a laptop logged in to HCP Terraform (`terraform login`) and `gh`, from the repo root; nothing is
  printed but `gh`'s confirmation:

  ```sh
  terraform -chdir=terraform/cloudflare-tokens init -input=false >/dev/null
  terraform -chdir=terraform/cloudflare-tokens output -raw cnb_site_deploy_token \
    | gh secret set CLOUDFLARE_API_TOKEN --env landing -R fjcloudaiconsulting/cnb-site
  ```

  Then re-run the repo's last `main` CI run; its deploy job no longer skips. After a rotation, run the same command.
- **Token made by hand** (or by another project): add it to `imported-tokens.json`.
  [`set-bootstrap-token.sh`](../terraform/cloudflare-tokens/set-bootstrap-token.sh) writes every such token in that
  shape to `~/Downloads/INFRA-133-imported-tokens.json` (`resources` as the exact compact string the API returns).
  The PR's plan must show the import and no change. Imported tokens have `prevent_destroy`, so dropping an entry makes
  the plan fail instead of deleting the token at Cloudflare. To stop managing one (Terraform rejects `removed` on a
  single `for_each` instance), use two PRs, each applied:
  1. Drop the entry, add a standalone `resource "cloudflare_account_token" "leaving"` with exactly the entry's values
     (same policy and permission group order, `resources` strings copied verbatim), and
     `moved { from = cloudflare_account_token.imported["<key>"] to = cloudflare_account_token.leaving }` (one argument
     per line). Plan: the move, 0 to change.
  2. Delete that resource and the `moved` block, add `removed { from = cloudflare_account_token.leaving }` with
     `lifecycle { destroy = false }` inside it. Plan: "will no longer be managed", 0 to destroy.

  An imported token with an expiry drops out of state once it expires and the next plan tries to create it with a past
  date: renew it (dashboard, then update `expires_on` in the file) or stop managing it as above before it expires.
- **Rotate a token Terraform made:** HCP Terraform > `cloudflare-tokens` > New run > Plan and apply, with "Replace
  resources" set to that token. The new token is created, the consumer rewritten, then the old one deleted. Then start
  a plan on the consumer's workspace to prove it.
- **Rotate an imported token:** its consumer is not in Terraform, so a replace would mint a value nothing receives.
  Wire the consumer first (a `tfe_variable`, or a GitHub secret resource with a credential to write it), or rotate
  it by hand in the dashboard (Roll) and set the new value at the consumer.
- **Rotate the team token** (`TFE_TOKEN`): HCP Terraform > Settings > Teams > `cloudflare-tokens` > Team API tokens >
  create a new one and delete the old, then store the new one as the sensitive env var `TFE_TOKEN` of workspace
  `cloudflare-tokens` (never through chat). It can only read runs and write the variables of workspace `cloudflare`.
- **Rotate the bootstrap token:** dashboard > Manage Account > Account API Tokens > the bootstrap > Roll, then
  `pbpaste | bash terraform/cloudflare-tokens/set-bootstrap-token.sh; pbcopy </dev/null` from the repo root (the
  clipboard is cleared even when the script fails).
- **Bootstrap token leaked:** its blast radius is the whole account. It can mint a token with any permission, widen
  any existing token, and roll any token (which hands out the new value), so treat every account token as exposed.
  1. Delete it in the dashboard (Manage Account > Account API Tokens), make a new one, store it with the script.
  2. Delete every account token not in `terraform/cloudflare-tokens` (tokens it minted survive its delete).
  3. Plan and apply `cloudflare-tokens`: policy drift on managed tokens shows up and is reverted.
  4. Replace-run every token Terraform made; Roll every imported one and set its value at its consumer.
  5. Read the account audit log for token creations, edits and rolls, and the zones' audit for what they did.

## Metrics to Grafana Cloud (Alloy)

One Grafana Alloy DaemonSet in `observability` (INFRA-85, design in [architecture.md](architecture.md), Telemetry)
sends metrics to the Grafana Cloud stack's OTLP gateway every 60 s (one screen for all of it: dashboard **Platform overview**, `/d/platform-overview`, INFRA-199):

- **Node:** CPU, memory, load, pressure, disk I/O, OOM kills, boot time (`job="node"`), from the host's `/proc` and `/sys` (recursive
  read-only mounts; the host's `/` is not mounted).
- **Pods and k3s:** per-container CPU, memory, throttling, OOM events and pod network from cAdvisor, plus the whole node
  (`id="/"`) and the k3s service (`id="/system.slice/k3s.service"`) (`job="cadvisor"`). Disk space is
  `container_fs_usage_bytes` / `container_fs_limit_bytes{id="/",device="/dev/root"}`; PVCs are local-path directories
  on that disk. Usage is against the full size, including ext4's reserved blocks (about 5%), so writes fail near 95%:
  alert at 85 to 90%. The kubelet's own `/metrics` is not scraped (about 58,000 control-plane series on k3s, which tripled
  Alloy's memory).
- **Apps:** whatever an app sends as OTLP/HTTP metrics or traces to `http://alloy.observability.svc:4318` from
  `tbd-prod` and `ziftbook-prod`, or `:4319` from `tbd-staging` and `ziftbook-staging` (`OTEL_EXPORTER_OTLP_ENDPOINT` in
  the namespace's `otel` ConfigMap; adoption is INFRA-105 for TBD and INFRA-106 for Ziftbook). The NetworkPolicy admits
  each namespace to its own port only (EDGE-04), so a pod still on the other port after an `otel.yaml` change sends
  nothing until it restarts. Alloy sets `deployment.environment.name` from the port (`production` or `staging`,
  whatever the app sent), drops app metrics named like the platform's own series (`up`, `scrape_*`, `node_*`,
  `machine_*`, `container_*`, `probe_*`, `log_retention_*`, in any case or separator: name app metrics `<app>.*`),
  refuses request bodies over 4 MiB, and refuses app data while its heap is over 144 MiB (the SDK retries; scrapes and
  logs are not affected). Alloy deletes `url.*`, `http.request.header.*`, `client.address`,
  `exception.message`, `exception.stacktrace` and the old `http.url`, `http.target`, `http.client_ip`, `net.sock.peer.addr`
  from data point, span, span event, scope and resource attributes (by key only: span names and messages are the app's to keep clean).

Traces (Ziftbook staging, INFRA-106; TBD staging, INFRA-105) are forwarded too. Logs: Ziftbook's (staging and prod, ZIF-89), read through the kube API (RBAC: pods and pods/log in the Ziftbook and TBD app namespaces only) and kept only when a line is a JSON object with `ts`, `level`, `logger` and `msg`. From TBD (staging and prod) only allowlisted events leave, rebuilt from a few fields ([TBD app alerts](#tbd-app-alerts)); see [Find a request's logs](#find-a-requests-logs). Config: [`clusters/hetzner/observability/alloy/config.alloy`](../clusters/hetzner/observability/alloy/config.alloy);
a change there rolls the pod (the ConfigMap name carries a hash).

**Credentials** are Secret `observability/grafana-cloud` (keys `otlp-endpoint`, `instance-id`, `token`), file
`clusters/hetzner/observability/grafana-cloud.secret.yaml`. The token belongs to a Grafana Cloud access policy with the
`metrics:write`, `traces:write` and `logs:write` scopes (`traces:write` since INFRA-106, `logs:write` since ZIF-89; editing a policy's scopes applies to its existing tokens, so the Secret does not change). To write or rotate it, create a new token on that policy (Grafana Cloud > Administration >
Cloud access policies > the policy > Add token), regenerate the whole file (only the public key is needed), merge,
restart, then delete the old token. The plaintext only passes through a pipe, never a file:

```sh
F=clusters/hetzner/observability/grafana-cloud.secret.yaml
read -rs T; printf %s "$T" | kubectl create secret generic grafana-cloud -n observability \
  --from-literal=otlp-endpoint='<OTLP endpoint>' --from-literal=instance-id='<Instance ID>' \
  --from-file=token=/dev/stdin --dry-run=client -o yaml \
  | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F"; unset T
grep -cE '(otlp-endpoint|instance-id|token): ENC\[' "$F"   # 3
# After the merge (env is read at start):
kubectl -n observability rollout restart ds/alloy
```

**Check** it is working:

```sh
kubectl -n observability get pods                 # alloy-xxxxx 1/1 Running; CreateContainerConfigError = Secret missing
kubectl -n observability logs ds/alloy --since=10m | grep -E 'level=(error|warn)'
# Nothing, or only "Failed to open directory, disabling udev device properties" once at start (harmless).
# A pod that never starts with a recursiveReadOnly error: the runtime lacks recursive read-only mounts.
# "401" or "Unauthorized" from otelcol.exporter.otlphttp: wrong token, instance ID or a revoked token.
# "Memory usage is above soft limit" from otelcol.processor.memory_limiter: app data is being refused; see Memory below.
kubectl -n observability top pod                  # memory: limit 256Mi
```

In Grafana Cloud, Explore with the Prometheus data source: `up` shows one series per job (`node`, `cadvisor`),
each 1. `sum by (namespace) (container_memory_working_set_bytes{container!=""})` shows memory per namespace.
For the Alloy UI (pipeline graph, component health): `kubectl -n observability port-forward ds/alloy 12345`, then
http://localhost:12345.

**Memory:** measured locally (Alloy v1.20.1, this config, the node's real cAdvisor payload, no app traffic yet) at
52 to 100 MiB working set: about 55 MiB anonymous memory plus up to about 45 MiB of the Alloy binary's page cache.
Request 128Mi (headroom for app metrics), limit 256Mi, `GOMEMLIMIT` 200MiB. Scraping the kubelet's `/metrics` as well took it to 160 MiB. If `kubectl top` shows it near the limit, look
for a new high-cardinality series in the app metrics before raising it. The app receivers' memory limiters (`limit`
180MiB, `spike_limit` 36MiB in `config.alloy`) refuse app data above 144 MiB of heap and must stay under `GOMEMLIMIT`:
raise the three together (`tests/test_telemetry_receiver.py` checks the order).

## Drain or lose an app node

Since INFRA-177, losing one app node (node-1 or node-2) keeps both prod apps serving. Their backend and frontend run two
replicas, one per app node (required anti-affinity), with a PodDisruptionBudget `minAvailable: 1`; cloudflared does the
same, and CoreDNS holds two replicas with a PDB (`clusters/hetzner/kube-system/coredns.yaml`). Prod pods leave a lost node after
30 s. The TBD scheduler, the Ziftbook worker, Flux and metrics-server are single pods and move to the other node.
Staging keeps one replica and is down until its pods move.

**Access.** Before draining, check which node holds the `netbird-state` volume (if NetBird is already down, run the
same two commands over SSH on a server, as `ssh root@$N1 k3s kubectl ...`).

```bash
PV=$(kubectl -n netbird get pvc netbird-state -o jsonpath='{.spec.volumeName}')
kubectl describe pv "$PV"
```

Read `Node Affinity` for `kubernetes.io/hostname`. If it names the node being drained, kubectl over NetBird drops
until the node is back and uncordoned. Run the drain and uncordon over SSH on another server with `k3s kubectl`, as
shown below. Use the SSH path in [Hetzner cluster bootstrap](#hetzner-cluster-bootstrap) from a machine in
`ssh_allowed_cidrs` in `terraform/hetzner`.

**Planned drain**, one app node at a time, from a different server. Kernel reboots use `ansible/reboot.yml`, which does
this for every node that needs it, db-1 last, and waits between nodes (ansible/README.md "Rolling reboot"; monthly, or
when a node shows `/var/run/reboot-required`). By hand:

```bash
ssh root@$N1 k3s kubectl drain node-2 --ignore-daemonsets --delete-emptydir-data --timeout=5m
# ... maintenance ...
ssh root@$N1 k3s kubectl uncordon node-2
```

While the node is cordoned, expect `Pending`: the evicted replica of each prod backend and frontend, the second CoreDNS
(its spread counts db-1 as an empty node) and NetBird when it lived there. They schedule onto the node when it is
uncordoned. Before draining the other app node, run `kubectl --kubeconfig ~/.kube/hetzner get nodes` from the owner
machine to confirm NetBird access is back. Wait until `kubectl get deploy -A` shows every prod backend and frontend,
cloudflared and CoreDNS at 2/2. Draining it earlier still evicts every pod without a PDB (Flux, the
scheduler, the worker, staging) and then times out on the PDB-covered ones, leaving it cordoned: uncordon it.
Meanwhile `rollout status` times out and READY shows 1/2 for those Deployments; that is the cordon, not the release.

**Reboot age.** Rule `NodeRebootOverdue` (group `node-reboot`, INFRA-219, applied as in [Memory alerts](#memory-alerts))
mails the owner daily for each node that has run over 35 days since its last boot (`node_boot_time_seconds`): the
monthly `reboot.yml` run is overdue. `reboot.yml` clears it once the node is back up. It skips a node without
`/var/run/reboot-required`, whose alert then stays: silence `instance=<node>` until the next run, or rerun with
`-e reboot_force=true` (every server, db-1 included).

**Lost node** (NotReady, not planned):

1. For about 50 s (the node monitor grace period) requests to its pods still fail; then their endpoints drop and the
   other replicas serve. Nothing to do.
2. Check it in the Hetzner console. If it is up but cut off from the private network, power it off there: its
   cloudflared keeps taking tunnel requests it cannot serve.
3. Once it is off, `ssh root@<other node> k3s kubectl taint node <node> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`
   (node-1 or node-2 only: on db-1 it would keep MySQL and Postgres off their pinned volumes).
   This force-deletes its pods, which otherwise stay `Terminating`. Hold every prod image merge until then: a
   `Recreate` rollout waits for those pods and takes the app down meanwhile. Never set the taint on a node that is
   still running.
4. If a TBD backend crash-loops in `migrate` after about 10 minutes, a session from the lost node still holds the
   migration lock: find it in `SHOW PROCESSLIST` on `mysql-0`, check its `Host` is in the lost node's pod range
   (`k3s kubectl get node <node> -o jsonpath='{.spec.podCIDR}'`), never the new pod's running migration, and `KILL` it (Ziftbook:
   `pg_terminate_backend` on the holder in `pg_locks` where `locktype = 'advisory'`, matched the same way on
   `client_addr` in `pg_stat_activity`).
5. When the node is back, remove the taint (`... taint node <node> node.kubernetes.io/out-of-service-`); the Pending
   replicas schedule onto it.

If the node holding `netbird-state` is permanently lost, use SSH for cluster access. The claim stays bound to a
local-path volume pinned to the dead node, so the pod stays `Pending` until both are gone: once the node is confirmed
gone, delete the old peer in NetBird, then `k3s kubectl -n netbird delete pvc netbird-state` and its PV (remove the
PV's finalizer if it hangs); Flux recreates the claim on its next sync. Then follow step 4 (NetBird) in
[Hetzner cluster bootstrap](#hetzner-cluster-bootstrap) to re-enroll the peer with a new setup key.

## Node memory and the upsize

Memory is read from the kubelet, and Grafana Cloud alerts on it (INFRA-108, [Memory alerts](#memory-alerts) below). Run the check
below before every new workload and when an alert fires.

### Check

```bash
export KUBECONFIG=~/.kube/hetzner
N=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
# available = node memory minus working set: what kubelet evictions use. rss leaves out page cache.
kubectl get --raw "/api/v1/nodes/$N/proxy/stats/summary" \
  | jq '.node.memory | {availableMi: (.availableBytes/1048576|floor), workingSetMi: (.workingSetBytes/1048576|floor), rssMi: (.rssBytes/1048576|floor)}'
kubectl describe node "$N" | sed -n '/Allocated resources/,/Events/p' | grep -E 'memory|Resource'   # requests, limits
kubectl get node "$N" -o jsonpath='MemoryPressure={.status.conditions[?(@.type=="MemoryPressure")].status}{"\n"}'   # False
# Containers killed for memory, and evicted pods: expect no output.
kubectl get pods -A -o json | jq -r '.items[] | select(any(.status.containerStatuses[]?; .lastState.terminated.reason == "OOMKilled" or .state.terminated.reason == "OOMKilled")) | "\(.metadata.namespace)/\(.metadata.name) OOMKilled"'
kubectl get pods -A --field-selector status.phase=Failed -o jsonpath='{range .items[?(@.status.reason=="Evicted")]}{.metadata.namespace}/{.metadata.name} Evicted{"\n"}{end}'
```

Baseline, 2026-10-04 12:11Z, TBD prod and Ziftbook staging live, little traffic: available 1335Mi (35%), working set
2497Mi, RSS 1806Mi, of which the k3s process (API server, datastore, kubelet, containerd) 846Mi and all pods 872Mi
(`mysql-0` 222Mi the largest). Requests 1916Mi (49%), limits 5290Mi (138%).

2026-10-05 10:48Z, the same plus Alloy (INFRA-85), k3s on `GOGC=50` and Flux capped at 256Mi (INFRA-80): available 1817Mi (47%),
working set 2014Mi, RSS 1594Mi, k3s process 625Mi, all pods 955Mi (`mysql-0` 235Mi the largest, Alloy 54Mi). Requests 2044Mi
(53%), limits 4010Mi (104%). Measured on the old Lightsail node (INFRA-80).

### Trigger

Upsize (a larger server type in `terraform/hetzner`) when any of these holds:

1. `availableMi` under **768** (20% of allocatable) for 30 minutes: alert `NodeMemoryLow` emails it (it uses 20% of
   the node's memory, 766Mi). Three checks on different days under 768 count too.
2. Any container `OOMKilled`, any `Evicted` pod, or `MemoryPressure=True`: alerts `NodeOOMKill` and
   `NodeMemoryPressure` (and `NodeMemoryCritical` on the way there). Evictions themselves have no metric: a dip
   under 100Mi shorter than the 60 s scrape can evict unseen, so run the check after any unexplained restart.
3. Before a new workload goes on the node: `availableMi` minus its expected use (the RSS of a comparable workload
   already running, else its memory requests) would land under 768. Memory requests above 85% of allocatable
   (3257Mi) also block it, since the scheduler stops placing pods.

### Request log retention

The privacy policy says request logs are kept "up to 7 days" (INFRA-130). They exist only as container stdout under
`/var/log/pods` on the node (Traefik access logging is off), and Ziftbook's JSON lines in Grafana Cloud Loki (ZIF-89). kubelet rotates
by size only (10Mi x 5 files, defaults), so a quiet container would keep lines for weeks. DaemonSet `observability/log-retention`
(`clusters/hetzner/observability/log-retention/`) runs hourly on every node: for every file under `/var/log/pods` it reads the first
line's timestamp, the oldest, and empties a live `*.log` or deletes a kubelet-rotated `*.log.<ts>[.gz]` once that line is
older than 6 days (worst case 6 days 1 hour). It covers every pod on the node (Ziftbook and the databases too). It never
unlinks a live log: `kubectl logs -f` on a truncated container goes quiet until reconnected, and a container keeps only
its last 0 to 6 days of history. After a clean pass it posts the gauge `log_retention_last_success_timestamp_seconds`
to Alloy's heartbeat receiver (`:4320`, which only the log-retention pods reach and which keeps only that gauge; the app
receivers drop the name, EDGE-04); Grafana rule `LogRetentionStale` (group `log-retention`, applied like the memory rules below, `api PUT
/api/v1/provisioning/folder/platform/rule-groups/log-retention grafana/log-retention.rules.json`) mails the owner when it is
over 3 hours old or absent (it fires until the first run after the first apply). Per node since INFRA-171 (the DaemonSet
labels its heartbeat `instance=<node>`); the rule ignores series without an `instance` label (the old single-node
heartbeat). A node removed for good keeps its series in the 7-day window, so it alerts until then: silence
`instance=<node>` for 7 days.

Check, read-only: `kubectl -n observability get ds log-retention`, `kubectl -n observability logs
ds/log-retention` (one line per file emptied or deleted), and for any pod `kubectl logs --timestamps <pod> -c <c> | head -1`
must be under 7 days old. Not covered: Cloudflare's own edge logs, and Mailgun's. The Ziftbook lines in Grafana Cloud
are kept 14 days, the Grafana Cloud Free plan's fixed retention ([configuration-map.md](configuration-map.md)).

### Memory alerts

Grafana Cloud evaluates rule group `node-memory` (folder Platform) every minute and emails the owner through contact
point `owner-email` (Grafana's own mail, no credential). Definitions: [`grafana/`](../grafana/). "Available" is the
kubelet's number, `machine_memory_bytes - container_memory_working_set_bytes{id="/"}` from cAdvisor, the same value as
`availableMi` in the check above (both 1779Mi on 2026-10-05). It read about 165Mi above node_exporter's `MemAvailable`
on 2026-10-05, because the working set leaves out inactive page cache.

Every rule in `grafana/` keeps its last state when its query errors (`execErrState: KeepLast`): a Grafana Cloud
outage between its ruler and its Prometheus (2026-10-20, 20:51 to 21:21 UTC, `dial tcp ... i/o timeout`) is not ours
and would otherwise fire every rule at once. While the query errors, no rule changes state (a firing one keeps firing, nothing new fires); check https://status.grafana.com.

| Alert | Fires when | Severity, repeat |
|---|---|---|
| `NodeMemoryLow` | available under 20% of the node (766Mi today) for 30 min | warning, daily |
| `NodeMemoryCritical` | available under 10% for 5 min | critical, every 4 h |
| `NodeMemoryPressure` | available under 200Mi at one evaluation (the kubelet sets MemoryPressure and evicts at 100Mi) | critical, every 4 h |
| `NodeOOMKill` | the kernel OOM-killed any process in the last 10 min (`node_vmstat_oom_kill`, containers and k3s alike) | critical, every 4 h |
| `NodeMetricsAbsent` | a node's `node` or `cadvisor` scrape is not up for 10 min (Alloy down, node down), per node seen in the last day: the alerts above are blind for it | warning, daily |

The thresholds are ratios, so they follow an upsize. When the cAdvisor series stop, the memory rules keep their last
state (no "resolved" mail while memory is still low) and `NodeMetricsAbsent` reports the gap. Trend: dashboard
**Node memory** (`/d/node-memory`), 7 days by default; the rules link to its panel.

The rules and the contact point are API-provisioned, so the Grafana UI cannot edit them (silences still work:
Alerting > Silences). The dashboard is not locked: UI edits to it are lost on the next apply. To change any of them,
edit the file in `grafana/`, merge, then apply it with a short-lived token: Grafana > Administration > Users and
access > Service accounts > Add service account (role Editor) > Add service account token (expiry 1 day). From the
repo root, in bash or zsh, with `<stack>` from the stack's URL (Cloud Portal > the stack > Launch); the token only
passes through `read -rs` and curl's stdin, never its arguments:

```bash
read -rs T; G=https://<stack>.grafana.net
api() { printf 'Authorization: Bearer %s\n' "$T" | curl -sS --fail-with-body -H @- -H 'Content-Type: application/json' -X "$1" "$G$2" --data-binary "@$3" && echo; }
api PUT /api/v1/provisioning/folder/platform/rule-groups/node-memory grafana/node-memory.rules.json
api PUT /api/v1/provisioning/folder/platform/rule-groups/node-reboot grafana/node-reboot.rules.json
api PUT /api/v1/provisioning/contact-points/owner-email grafana/contact-point.json
api POST /api/dashboards/db grafana/node-memory.dashboard.json
api POST /api/dashboards/db grafana/platform-overview.dashboard.json
unset T
```

Each call prints the JSON Grafana returns; an error prints its reason. Then delete the service account. A fresh
stack first needs the folder (`POST /api/folders` with `{"uid":"platform","title":"Platform"}`) and the contact point
once (`POST /api/v1/provisioning/contact-points`).

### Synthetic uptime

Grafana Cloud Synthetic Monitoring (INFRA-172) probes `https://app.thebetterdecision.com/health` (liveness, no database: the database probes are internal only, INF-09) and
`https://app.ziftbook.com/api/healthz` (the backend's readiness path) from the outside, expecting 200, and replaces the
Route 53 health check. Rule `ProdEndpointDown` (group `synthetic-uptime`, folder Platform) emails `owner-email` when
`probe_success` averages under 0.5 over 6 minutes for 2 minutes (both probes failing). No data fires only when both checks report nothing; one check disappearing resolves its own series silently, then every 4 h.
Payloads: [`grafana/synthetic-*.json`](../grafana/).

Free tier: 100,000 test executions a month; one HTTP check run from one probe is one execution. Every 2 minutes is
21,600 runs in a 30-day month (22,320 in 31 days) per check per probe; 2 checks x 2 probes = 89,280, inside the limit
with 10% to spare. Every minute would be 178,560 and bill. Adding a third probe or check needs a slower frequency.
Verify the limit in the stack's Synthetic Monitoring usage page before applying.

Apply (once, then on every payload change). Token: Grafana > Testing & synthetics > Synthetics > Config > Access
tokens > Generate (the SM access token, not a Grafana service account); the API URL is on the same Config page
(`https://synthetic-monitoring-api-<region>.grafana.net`). From the repo root, in bash or zsh, with `jq`:

```bash
read -rs T; S=https://synthetic-monitoring-api-<region>.grafana.net
sm() { curl -sS --fail-with-body -H @<(printf 'Authorization: Bearer %s\n' "$T") -H 'Content-Type: application/json' "$@"; }
sm "$S/api/v1/probe/list" | jq -r '.[] | select(.public) | [.id, .name, .region, .public, .online] | @tsv'
```

Pick two EU probes in different countries from that list (for example Frankfurt and Amsterdam), then:

```bash
P='[<id1>,<id2>]'
for f in grafana/synthetic-*.check.json; do
  jq --argjson p "$P" '.probes = $p' "$f" | sm -X POST "$S/api/v1/check/add" --data-binary @- && echo
done
```

`check/add` is not idempotent: a second run fails on the duplicate job and target. To change a check, list it
(`GET /api/v1/check/list`), then `POST /api/v1/check/update` with the same body plus its `id` and `tenantId`
(applied 2026-10-20: `tbd-prod-health` is 94560, `ziftbook-prod-health` 94561, tenant 18203, probes 14 Frankfurt and 19
Paris). Then apply the rule with a Grafana service account token (role Editor, expiry 1 day, as under
[Memory alerts](#memory-alerts)), in its own variable so `$T` stays the SM token:

```bash
read -rs GT; G=https://<stack>.grafana.net
printf 'Authorization: Bearer %s\n' "$GT" | curl -sS --fail-with-body -H @- -H 'Content-Type: application/json' \
  -X PUT "$G/api/v1/provisioning/folder/platform/rule-groups/synthetic-uptime" --data-binary @grafana/synthetic-uptime.rules.json && echo
unset GT
```

Check: the checks show Up in Synthetics, and `probe_success{job="tbd-prod-health"}` returns 1 in Explore. To test the
alert, point one check at a 404 path, wait for the `ProdEndpointDown` mail (within 10 minutes: the 404 URL is a new
series, so it fires after the 2 min pending), then restore it from git:

```bash
jq '.probes=[14,19] | .id=94561 | .tenantId=18203 | .target="https://app.ziftbook.com/api/healthz-alert-test"' \
  grafana/synthetic-ziftbook-prod-health.check.json | sm -X POST "$S/api/v1/check/update" --data-binary @- && echo
# after the mail:
jq '.probes=[14,19] | .id=94561 | .tenantId=18203' grafana/synthetic-ziftbook-prod-health.check.json \
  | sm -X POST "$S/api/v1/check/update" --data-binary @- && echo
```

The test alert's series (the 404 URL) then stops and resolves by itself. Finally revoke the token and clear it:
`sm -X DELETE "$S/api/v1/token/delete"; unset T S`, and delete the service account.

### Ziftbook app alerts

Rule group `ziftbook-app` (folder Platform, ZIF-89) watches Ziftbook production through the metrics the app already
exports over OTLP. Grafana Cloud promotes `service.name` and `deployment.environment.name` to labels, so the queries
select `deployment_environment_name="production"`; staging raises nothing, except `ZiftbookFrontendDown`. A pod's counters start a new series
(`service.instance.id` is per process), so the two counter rules take "now minus the last value seen up to a day before the
window, or 0 if the series is newer" instead of `increase()`, which never counts a series' first jump; looking back a
day, not one sample, keeps an export gap from counting a pod's lifetime total as new. A dead or stuck worker is first
the [Healthchecks.io check](#ziftbook-worker-heartbeat-healthchecksio) (ZIF-21, about 6 min); `ZiftbookJobQueueStuck`
also fires about 2 min later, because its no-data case is what catches a worker that runs but exports no metrics.

| Alert | Fires when | Severity, repeat |
|---|---|---|
| `ZiftbookApiErrors` | 5 or more API responses with a 5xx in 10 min (`http_server_request_duration_seconds_count`, FastAPI's native metric; `/api/healthz` is not counted). An absolute count, sized for pre-launch traffic: switch to a ratio once production serves about one request a second | critical, every 4 h |
| `ZiftbookJobsGaveUp` | any job given up after its 5th attempt in the last hour, per kind (`ziftbook_job_runs_total{job_outcome="gave_up"}`). Never retried by the worker | warning, daily |
| `ZiftbookRefundFailed` | a refund did not reach the client in the last hour, per `payment_kind` (`ziftbook_payment_outcomes_total{payment_outcome="refund_failed"}`): Stripe refused the refund (a disputed charge, a closed account) or an issued refund failed later. Counted once; the booking is flagged for the business | warning, daily |
| `ZiftbookJobQueueStuck` | the oldest due job of a kind waited over 10 min for 5 min (`ziftbook_job_queue_oldest_age_seconds`; the worker polls every 30 s), or no queue metric at all: the worker reports every kind every minute, 0 when empty | critical, every 4 h |
| `ZiftbookErasureLedger` | an ERROR line of the [erasure ledger](#ziftbook-erasure-ledger) in the last hour, per `msg`, from the Loki data source (ZIF-58): `job gave up` with `job_kind` `erasure.ledger` (an erasure is missing from the ledger: fix the worker's ledger settings, then `python -m app.ledger backfill`), the worker's `erasure ledger unset` (same fix), `refund held after a reapply` (a refund waits for a person after a restore; the line carries `booking_id`), `ledger entry refused` (a reapply stopped; inspect the entry its `key` names), `contact hold purged late` | critical, every 4 h |
| `ZiftbookFrontendDown` | no `frontend` container running in `ziftbook-prod` or `ziftbook-staging` for 10 min, per namespace (`absent_over_time` on cAdvisor's `container_memory_working_set_bytes` over 5 min, then 5 min pending). The frontend has no OTel of its own; the same check as `TbdProcessDown`'s frontend. A frontend crash-looping with the 5 min back-off can flap it | warning, daily |

When one fires:

```sh
export KUBECONFIG=~/.kube/hetzner
# -l reads every replica (deploy/backend reads one pod) and needs --tail=-1; fromjson? skips a line that is not JSON, such as a crash traceback.
kubectl -n ziftbook-prod logs -l app=backend -c backend --tail=-1 --since=30m | jq -cR 'fromjson? | select(.level == "ERROR" or .status >= 500)'
kubectl -n ziftbook-prod logs -l app=worker -c worker --tail=-1 --since=2h | jq -cR 'fromjson? | select(.msg == "job gave up" or .level == "ERROR")'
kubectl -n ziftbook-prod logs -l 'app in (backend,worker)' --all-containers --tail=-1 --since=2h | jq -cR 'fromjson? | select(.msg == "refund refused" or .msg == "refund failed")'
```

Each line carries `request_id` (also in the `X-Request-ID` response header) and `trace_id`; a job line carries
`job_id` and `job_kind`. Errors are logged as the class and frames only. A given-up job keeps its `last_error` in the
`jobs` table; resending it is an app decision, not an infra one. A `refund refused` line carries `intent` and `stripe_request_id`, a `refund failed` line `intent` and `refund`: the business re-sends the refund from its Stripe Express dashboard, and the booking's flag clears itself when Stripe reports the money refunded. Older lines, or a pod that is gone: [Find a request's logs](#find-a-requests-logs).

Apply as under [Memory alerts](#memory-alerts):
`api PUT /api/v1/provisioning/folder/platform/rule-groups/ziftbook-app grafana/ziftbook-app.rules.json`. Check in
Explore that `count by (__name__, service_name) ({__name__=~"http_server_request_duration_seconds_count|ziftbook_job_runs_total|ziftbook_job_queue_oldest_age_seconds", deployment_environment_name="production"})`
returns the names with `service_name` `ziftbook-api` or `ziftbook-worker` (tbd-prod has the same HTTP metric): a
misnamed metric or label leaves its rule silent, except `ZiftbookJobQueueStuck`, which fires on no data.
`ziftbook_job_runs_total` exists only after a job has run since the worker started, and the HTTP metric only after real
API traffic.
`ZiftbookErasureLedger` queries the stack's Loki data source by uid `grafanacloud-logs`: check it exists with
`api GET /api/datasources/uid/grafanacloud-logs /dev/null`, and that its query, pasted into Explore, runs (no lines is
the normal result).
For `ZiftbookFrontendDown` (and the TBD frontends), `count by (namespace) (container_memory_working_set_bytes{job="cadvisor", container="frontend"})`
returns the four app namespaces.

### TBD app alerts

Rule group `tbd-app` (folder Platform) watches that every TBD process runs and the TBD backend's CSP report sink in production
(`tbd_security_csp_reports_total`, service `tbd-api`; the counter exists once prod runs a tbd release that includes it, expected 0.303.1). A series appears only on the
first report with that `outcome`, so the rules count new reports the same way as the Ziftbook counter rules (now
minus the last value seen up to a day before the window, or 0 if the series is newer) and treat no data as OK.

Liveness (INFRA-200): every backend-image process exports `tbd_process_up` = 1 every 60 s, traffic or not (TBD-649,
tbd 0.302.0 on), labelled `service_name` and `deployment_environment_name`. The frontend has no OTel, so its check is
cAdvisor's `container_memory_working_set_bytes{container="frontend"}` in the namespace, relabelled `tbd-frontend`. Each
expected process is named in the rule, so `absent_over_time(...[5m])` returns one series per missing one: 5 min with no
sample, then 5 min pending, about 10 min after the last export. A rollout (the scheduler and staging are `Recreate`)
is back within 2 min. The migrate Job is short-lived and has no rule. When Alloy or a node's cAdvisor is down these can
fire alongside `NodeMetricsAbsent`.

| Alert | Fires when | Severity, repeat |
|---|---|---|
| `TbdCspReportsDropped` | any CSP report dropped in the last hour because the global budget was spent (`outcome="global_budget"`): later reports in that window are not stored | warning, daily |
| `TbdCspReportSinkFailing` | any CSP report not stored in the last hour because the counter store or the write failed (`outcome` `counter_unavailable` or `write_failed`); the sink fails open | warning, daily |
| `TbdProcessDown` | a production process reported nothing for 10 min: `tbd-api`, `tbd-scheduler` (`tbd_process_up`) or `tbd-frontend` (cAdvisor, namespace `tbd-prod`). The scheduler has no other alarm; a dead `tbd-api` also trips `ProdEndpointDown` | critical, every 4 h |
| `TbdStagingProcessDown` | the same on staging: `tbd-api`, `tbd-mcp` and `tbd-frontend` (namespace `tbd-staging`). Staging has no scheduler pod | warning, daily |
| `TbdNoSuperadmin` | the scheduler's superadmin probe counts 0 active platform superadmins in production (`tbd_platform_active_superadmins` < 1): a populated install where `/admin` refuses everyone. The count gauge, not the probe's ERROR line: tbd-prod logs are not shipped | critical, every 4 h |
| `TbdPlanRolloverFailed` | `plans.rollover.failed` or `plans.rollover.reload_failed` logged in the last 15 min, tbd-prod or tbd-staging: a period closed (or was created) and an org's plan Budget was not rolled into it. Nothing retries it until someone opens that org's Budgets or Forecasts page (`ensure-future`). `reload_failed` usually means the database was gone | warning, every 4 h |
| `TbdPlanRolloverSkippedBusy` | the same org's rollover skipped as busy (`plans.rollover.skipped_busy`, its plans locked by a concurrent change) 3 times or more in 24 h. Once now and then is expected | warning, daily |
| `TbdSuperadminProbeStale` | `tbd_platform_active_superadmins_probed_at_seconds` (the probe's last successful read, scheduler, production) is more than 45 min old, three ticks, or missing, for 15 min: `TbdNoSuperadmin` cannot fire. The gauge re-exports its last value, so the age is what shows a stalled probe | warning, daily |

When one fires: `kubectl -n tbd-prod logs -l app=backend -c backend --tail=-1 --since=2h` around the window. A burst
of dropped reports is either a real CSP regression (a release that blocks its own assets) or someone flooding the
report endpoint; the app decides which, not infra.

When `TbdNoSuperadmin` fires: recover a superadmin with tbd's `docs/operations/SUPERADMIN_RECOVERY.md`. When
`TbdSuperadminProbeStale` fires: `kubectl -n tbd-prod logs deploy/scheduler --since=2h | grep -E 'superadmin_floor|tick'`
for `scheduler.superadmin_floor.failed` (the database read fails) or no `scheduler.tick.complete` (the loop is stuck).

Rollover alerts (Loki, `service_namespace="tbd"`): Alloy reads the `backend` and `scheduler` containers in tbd-staging
and tbd-prod and ships a line only when its `msg` is one of `plans.rollover.failed`, `plans.rollover.reload_failed`,
`plans.rollover.skipped_busy`, and then only its `ts`, `level`, `logger`, `msg`, `org_id` and `plan_ids`: TBD's other
records can hold emails, IPs and paths, and the traceback stays on the node. A new event is an edit to the allowlist in
`config.alloy` (the tests hold every TBD log rule to it). Plans is gated off in production, so the rules are silent
there until it ships. When one fires: the event's traceback is in
`kubectl -n <ns> logs deploy/backend -c backend --since=2h | grep plans.rollover` (or `deploy/scheduler` in tbd-prod);
the org is the alert's `org_id`. Opening that org's Budgets page retries the rollover.

Fire test (staging, after Flux applied the Alloy change and the rules are in): write synthetic lines to the backend's
stdout, then wait for the next evaluation (1 min, `for` 0s):

```sh
for m in failed skipped_busy skipped_busy skipped_busy; do
  kubectl -n tbd-staging exec deploy/backend -c backend -- python -c 'import json,sys,datetime
open("/proc/1/fd/1","w").write(json.dumps({"ts":datetime.datetime.now(datetime.UTC).isoformat(),"level":"ERROR","logger":"firetest","msg":"plans.rollover."+sys.argv[1],"org_id":0})+"\n")' "$m"
done
```

Expect a `TbdPlanRolloverFailed` mail for tbd-staging and a `TbdPlanRolloverSkippedBusy` mail for org `0`. Both
resolve by themselves (15 min and 24 h windows). In Explore,
`{service_namespace="tbd"} | json` shows the four lines with only the six fields.

When a process alert fires: `kubectl -n tbd-prod get pods` (or `tbd-staging`) for a pod that is not Running or keeps
restarting, then its `kubectl logs --previous`. All pods Running: the process runs but its export fails, so check the
`otel` ConfigMap and [Metrics to Grafana Cloud](#metrics-to-grafana-cloud-alloy).

Apply as under [Memory alerts](#memory-alerts):
`api PUT /api/v1/provisioning/folder/platform/rule-groups/tbd-app grafana/tbd-app.rules.json`. The metric name is
not yet confirmed: after that release runs and a first CSP report arrives, check in Explore that
`count by (__name__, service_name, outcome) ({__name__=~"tbd_security_csp_reports.*", deployment_environment_name="production"})`
returns `tbd_security_csp_reports_total` with `service_name` `tbd-api`; a different name or label leaves both rules silent.
Before applying the rollover rules, the Alloy change must have rolled out:
`kubectl auth can-i get pods/log -n tbd-staging --as=system:serviceaccount:observability:alloy` says yes.
Before applying the process rules, check that
`count by (service_name, deployment_environment_name) (tbd_process_up)` returns the four pairs `tbd-api` and
`tbd-scheduler` in production, `tbd-api` and `tbd-mcp` in staging: a different name or label fires the rule for that
process at once (it fails loud, not silent).
Before applying the superadmin rules, check in Explore that
`max by (service_name) (tbd_platform_active_superadmins_probed_at_seconds{deployment_environment_name="production"})`
returns `tbd-scheduler` with a recent epoch (a different name makes `TbdSuperadminProbeStale` fire at once), and that
`max by (service_name) (tbd_platform_active_superadmins{deployment_environment_name="production"})` returns
`tbd-scheduler` with a value of 1 or more (a different name leaves `TbdNoSuperadmin` silent).

### Find a request's logs

Ziftbook's log lines (staging and prod) are in Grafana Cloud Loki for 14 days (ZIF-89). Grafana > Explore > the stack's
Loki data source, with the `request_id` from the `X-Request-ID` response header, or a `trace_id`:

```logql
{service_namespace="ziftbook", k8s_namespace_name="ziftbook-prod"} | json | request_id="<X-Request-ID>"
{service_namespace="ziftbook", k8s_namespace_name="ziftbook-prod"} | json | trace_id="<trace id>"
{service_name="ziftbook-worker", k8s_namespace_name="ziftbook-prod"} | json | job_id="<job id>"
{service_name="ziftbook-api", k8s_namespace_name="ziftbook-prod"} | json | level="ERROR"
```

Stream labels: `service_name` (`ziftbook-api`, `ziftbook-worker`, `ziftbook-migrations`, `ziftbook-frontend`),
`service_namespace="ziftbook"`, `k8s_namespace_name` and `k8s_container_name`. The pod is structured metadata, not a
label: `| k8s_pod_name="backend-..."` tells the two prod backend replicas apart. From a trace in Tempo, "Logs for this
span" matches on `service_name` and `service_namespace`.

Only a line that is a JSON object with `ts`, `level`, `logger` and `msg` is sent (the privacy notices cover the app's
own records only). A crash traceback, raw alembic or Next.js output, or anything else stays on the node: read it with
`kubectl logs` (as in [Ziftbook app alerts](#ziftbook-app-alerts)) while the pod lives. A new Alloy pod, on every
change to `config.alloy`, re-reads each container's current log file and sends its last hour again; the copies are
identical lines.

Nothing arrives? In order:

```sh
export KUBECONFIG=~/.kube/hetzner
kubectl -n observability logs -l app=alloy --prefix --tail=-1 --since=1h | grep -iE 'forbidden|/v1/logs|error' | tail   # 401/403 on /v1/logs: the token lacks logs:write
kubectl auth can-i get pods/log -n ziftbook-prod --as=system:serviceaccount:observability:alloy   # yes (tbd-* too); -n data must say no
```

Then the drop counters (`kubectl -n observability port-forward ds/alloy 12345`, then
`curl -s localhost:12345/metrics | grep loki_process_dropped_lines_total`): reason `not_app_json` is a JSON object
missing one of the four keys (`not_tbd_event`: a TBD line not on the allowlist, which is nearly all of them), `replay` a line over an hour old. A line that is not a JSON object is dropped without a
count.

### Node disk

Rule `NodeDiskHigh` (group `node-disk`, folder Platform, ZIF-89) mails the owner when a node disk is over 80% full for
30 min, daily, from cAdvisor's `container_fs_usage_bytes / container_fs_limit_bytes` for the node (`id="/"`). It
covers every node's root disk and, on db-1, `/dev/sdb`, the Hetzner volume that holds the MySQL and Postgres data
(41.9 GB, 0.3 GB used on 2026-10-17). A silent scrape is `NodeMetricsAbsent`'s job. Apply:
`api PUT /api/v1/provisioning/folder/platform/rule-groups/node-disk grafana/node-disk.rules.json`. When it fires
for `/dev/sdb`: grow the volume (below); for a root disk, look for old images (`k3s crictl rmi --prune`) and logs first.

**Grow the DB volume** (one-way: a Hetzner volume never shrinks, and it is billed by size). The databases keep running.

1. PR raising `size` (GB) of `hcloud_volume.db` in `terraform/hetzner/main.tf`. Before merging, check the PR's plan
   shows `hcloud_volume.db` updated in place, never replaced; then merge and approve the `hetzner` run in TFC.
2. On db-1 over SSH, grow the ext4 filesystem online:
   `resize2fs "$(findmnt -no SOURCE /var/lib/rancher/k3s/storage)"`.
3. Check: `df -h /var/lib/rancher/k3s/storage` shows the new size.

## GHCR retention

Workflow `GHCR Retention` ([`ghcr-retention.yml`](../.github/workflows/ghcr-retention.yml), settings in [configuration-map.md](configuration-map.md)). Each run plans all selected packages first and writes a table per package (kept by reason, delete count) and the delete list (id, digest, tags, age) to the run summary; any abort means zero deletes. The cap `max_deletes` (default 150) is per package and counts only packages that will delete (app in `DELETE_APPS`, delete mode); a dry-run package never trips it, an over-cap deleting package aborts everything.

Dry run (always safe, also the weekly run while `DELETE_APPS` is empty): `gh workflow run ghcr-retention.yml --repo fjcloudaiconsulting/cloud-infra -f mode=dry-run -f app=all`, then `gh run watch` and read the summary. Check that every row to delete is untagged or sha- only, and that no id is a release you still run.

Enabling an app (ziftbook first, tbd later, same steps):

1. Grant the repo cloud-infra the Admin role on each of the app's packages (Package settings > Manage Actions access).
2. PR: set `DELETE_APPS: "ziftbook"` in the workflow. Merge it.
3. Dry run for that app, read the list, then `gh workflow run ghcr-retention.yml --repo fjcloudaiconsulting/cloud-infra -f mode=delete -f app=ziftbook`.
4. Check the next release promote and smoke stay green. Right after the first real delete, check whether `version_count` still matches the listing (the script cannot tell whether soft-deleted versions are counted); a red `does not match` run on the next dry run means it does.

Restoring a version within 30 days of the delete: the run log lists each deleted id. With `gh api --method POST /orgs/fjcloudaiconsulting/packages/container/<name, / as %2F>/versions/<id>/restore`. The restored version comes back with its digest and tags (check in the package's Versions list).

Promoting a release of a commit older than 30 days: `promote-release` never rebuilds, and its `sha-<commit>` version was pruned, so it fails on the provenance check. Rebuild that commit first (re-run the app's build-image workflow on it), then promote.

## Upgrade k3s

k3s is upgraded by Rancher's system-upgrade-controller (`clusters/hetzner/system-upgrade/`, INFRA-179), not by hand.
The k3s pin lives twice: `version` in both Plans (`plans.yaml`, the source of truth for the running cluster) and
`k3s_version` in `ansible/group_vars/all.yml` (what a rebuilt node installs). Renovate bumps both in one PR, a patch
only after the release is 7 days old. Its tests fail until the PR also carries the new version's `k3s_binary_sha256`
line (the sha256 a rebuilt node's binary is checked against; `group_vars/all.yml` has the command): add it on the
Renovate branch. Merging that PR is the upgrade: Flux applies the Plans and the controller rolls
the servers one at a time. The two app nodes go first, in no fixed order (Plan `k3s-app`: cordon, drain, upgrade,
uncordon), then db-1 (Plan `k3s-db`: cordon only, no drain, because its local-path volumes would take the databases
down). db-1's prepare waits until every app node carries the new version's label, so it is always last. Each prepare
also waits for every node Ready and fails (the job retries) while another node is cordoned. The controller's job
backoff limit is 99 and finished jobs live 900 s (`SYSTEM_UPGRADE_JOB_BACKOFF_LIMIT`,
`SYSTEM_UPGRADE_JOB_TTL_SECONDS_AFTER_FINISH`). `k3s-db` has no job deadline, so its blocked prepare retries for
hours; `k3s-app` has a 1800 s deadline.

A roll happens only on a version change (or when a node's `plan.upgrade.cattle.io/<plan>` label is removed). Editing a
Plan's prepare script, drain flags or images does not re-run anything: the Plan hash covers only the version, the
service account and Secrets, and the edit applies to the next roll. Merge such an edit while both Plans are complete
(`kubectl -n system-upgrade get plans`): during a roll the controller replaces the running job with the edited one.

**Before merging**
1. Every node Ready and nothing cordoned: `kubectl get nodes -L role`. No `ansible/reboot.yml` run in progress.
2. etcd snapshot on node-1: `ssh root@<node-1 public IPv4> k3s etcd-snapshot save --name pre-<version>` (there is no
   rollback by revert, see below; the snapshot is the way back).
3. Tell the tbd and ziftbook sessions: prod keeps one of two replicas through each app node (INFRA-177), staging has a
   short outage.

**Watch** over SSH on a server (about 15 to 20 minutes in total: per app node a 60 s guard, the drain, the upgrade and
a 2 min delay; db-1 after both). NetBird's volume is pinned to node-2, so every node-2 drain drops kubectl over
NetBird for minutes, not only a failed one ([Drain or lose an app node](#drain-or-lose-an-app-node)):

    ssh root@<server public IPv4> k3s kubectl -n system-upgrade get plans,jobs,pods
    ssh root@<server public IPv4> k3s kubectl get nodes -L role -w
    ssh root@<server public IPv4> k3s kubectl -n system-upgrade logs -f job/<job> -c prepare

`-c prepare` shows the prepare output (the default container is `upgrade`, and while the init container runs only `-c
prepare` answers). At the running version (a rehearsal) each upgrade job logs "Binary already been replaced" and k3s
is not restarted, which still proves the order: cordon, drain on app nodes only, uncordon, db-1 last. Check
`/readyz/etcd` on each server and the prod hosts after the roll, then run the [post-deploy smoke](#post-deploy-smoke).

**Pause.** One node: `kubectl label node <node> plan.upgrade.cattle.io/<plan>=disabled --overwrite`; resume by
removing the label (`plan.upgrade.cattle.io/<plan>-`), but removing it on a node that is already done re-runs that
node. Pausing an app node also holds db-1, whose gate waits for every app node. Everything: `flux suspend
kustomization flux-system` and `kubectl -n system-upgrade scale deploy/system-upgrade-controller --replicas=0`; undo
both to resume.

**A node left cordoned** (job failed or was paused mid-way): the next prepare refuses to run while any other node is
cordoned. Find why the job failed (`kubectl -n system-upgrade logs job/<job> -c prepare`), fix it, and `kubectl
uncordon <node>` once it is Ready. If no new job appears for that Plan, restart the controller (`kubectl -n
system-upgrade rollout restart deploy/system-upgrade-controller`): a job that hit its deadline (DeadlineExceeded) can
leave the Plan idle.

**No rollback by revert.** k3s-upgrade refuses a downgrade ("Current ... is higher"): fix forward with a newer
release, or restore the etcd snapshot.

**Break-glass.** If node-2's upgrade fails, kubectl over NetBird stays down: `ssh root@<public IPv4> k3s kubectl ...`
([Hetzner nodes](#hetzner-nodes-ansible-rebuild-break-glass)).

**Minors** (Renovate waits for a tick on the Dependency Dashboard): read the release notes, one minor at a time, and
change in the same PR the k3s-ansible pin (`ansible/requirements.yml`) and the kubectl image, tag and digest, in
`system-upgrade/kustomization.yaml` (it must stay within one minor of the server). A rebuilt node installs
`k3s_version` and is upgraded on join.

**Supply chain.** The Plans run `rancher/k3s-upgrade` privileged as host root, so every `prepare` and `upgrade` image is
pinned as `rancher/k3s-upgrade:<version with - for +>@sha256:<multi-arch index digest>` (K8S-02). The controller appends
the version only to an untagged image; a tagged one runs as written. Renovate moves the tag and digest of all four lines
with `version` in the k3s PR, under the same 7-day release age and minor approval, and never proposes a digest-only
change, so a tag pushed again is not followed. `tests/test_upgrade_image_pins.py` fails a PR whose images and `version`
disagree. To set one by hand: `docker buildx imagetools inspect rancher/k3s-upgrade:<tag>`, the top `Digest:` line. The
controller image is pinned by digest in `system-upgrade/kustomization.yaml`; a new controller tag means re-vendoring
`crd.yaml` and `system-upgrade-controller.yaml` by hand. `rancher/kubectl` in that file is pinned by tag and digest (the
multi-arch index: `docker buildx imagetools inspect rancher/kubectl:<tag>`, top-level `Digest`) and bumped by hand with
k3s minors: no Renovate manager sees it, so its patch releases are not tracked. The controller reads it at start, so a
change reaches the Jobs after the controller's next restart.

## Hetzner nodes: Ansible, rebuild, break-glass

Host config and k3s live in `ansible/`, run by hand from that directory; the procedures are in
[`ansible/README.md`](../ansible/README.md): "Steady-state run" (any Ansible change), "Rolling reboot" (kernel
updates), "Rebuilding one node" (app node, node-1 and db-1 each have their own steps) and "Volume-missing drill
(db-1)", which also shows what the mount guard does. Who did what on the API: "API audit log" there (each server
keeps its own log; it starts after a `-e k3s_reconfigure=true` run). The cluster's Pod Security defaults for namespaces
without their own labels: "Pod Security defaults" there (they too start after that run; do its dry-run check first).
For a tunnel hostname, see [Add a public hostname for an app](#add-a-public-hostname-for-an-app).

**Break-glass**, when kubectl over NetBird is gone: `ssh root@<public IPv4> k3s kubectl ...` on any server, from an
address in the `hetzner` workspace variable `ssh_allowed_cidrs` (a new home address means updating that variable and
applying first; each entry must be a /24 or narrower). With SSH gone too, use the Hetzner Cloud Console, your project > Servers > the server: Power
(power cycle) and Console (VNC). The servers have no root password (SSH key only), so the console login first needs
Rescue > Reset root password (only on a running OS with the qemu guest agent), or Rescue > Enable rescue & power cycle
to mount the root disk from the rescue system. Afterwards lock root's password again: `passwd -l root`.

**Changing the NetBird pod** (`clusters/hetzner/netbird/netbird.yaml`): it is the kubectl path itself, so merge with
break-glass ready. Within about 10 minutes Flux recreates the pod on the same node (its volume pins it); kubectl over
NetBird drops until the peer reconnects with the identity on its volume (no setup key is needed). Check over SSH, then
over NetBird:

```bash
ssh root@<public IPv4> k3s kubectl -n netbird get pods -o wide   # 1/1 Running, RESTARTS 0
ssh root@<public IPv4> k3s kubectl -n netbird logs deploy/netbird --since=10m | grep -iE 'read-only file system|permission denied'   # nothing
kubectl get nodes   # from your device: 3 Ready; the NetBird dashboard shows hetzner-k3s connected
```

A crash loop or either error means the client writes outside its two mounts (the state volume and `/tmp`):
`git revert` the merge commit and merge the revert; Flux restores the previous pod within its interval, and SSH
carries kubectl until then.

## Hetzner cluster bootstrap

One time, for the new cluster (INFRA-171, epic INFRA-164): `clusters/hetzner/` is its Flux path (final, never moved),
reconciled from `main`. Three k3s servers: node-1 and node-2 (`role=app`), db-1 (`role=db`,
taint `role=db:NoSchedule`, local-path storage on the Hetzner volume). No Traefik: ingress is the Cloudflare Tunnel
`hetzner-k3s` (`terraform/cloudflare/tunnel.tf`). App environments move later, one ticket each (INFRA-173, INFRA-181,
INFRA-175). Steps marked **owner** need the owner's accounts or the offline age key; key material only ever passes
through `read -rs`, a pipe or `ssh` stdin, never the screen, argv or a plaintext file. Run everything from the repo
root on `main` at the merged SHA, in bash or zsh.

What is in the tree and why:

- **Copied byte for byte** (SOPS files are bound to the age key, not to a path, so a copy decrypts): `sops-smoke`,
  `observability/grafana-cloud` (write-only token; per-node series via `instance`), `data/mysql`, `data/postgres`,
  `data/postgres-ziftbook-prod` (the same passwords keep the app Secrets valid when each environment moves with its
  dump), `data/backup-s3` (the put-only uploader key). **Not copied**: the NetBird setup key (single-use, spent on
  the old Lightsail node), the `ghcr-pull` and app Secrets (they move with their environment), Valkey (removed by INFRA-122
  before `tbd-prod` moves), Traefik and its certificates (no Traefik here).
- `data/db-backup` dumps every set (`DUMP_SETS` lists all four).
- `observability/log-retention` is a DaemonSet on every node (db-1 included), and its heartbeat carries the node name.

**1. k3s (lead).** `ansible/README.md`, First bootstrap. Then `N1=<node-1 public IPv4>` in this shell and
`ssh -i ~/.ssh/fjc-hetzner-deploy root@$N1 k3s kubectl get nodes -L role` lists node-1, node-2, db-1 Ready with their
roles. Every `ssh` below uses that key (`ssh-add ~/.ssh/fjc-hetzner-deploy` once, or add `-i` to each).

**2. `sops-age` (owner).** The same private key as the old cluster (`.sops.yaml` has one recipient):

```bash
ssh root@$N1 k3s kubectl create namespace flux-system
# Wait for the prompt, then paste the AGE-SECRET-KEY line (74 chars); anything else changes nothing.
read -rsp 'Paste the key line, then Enter: ' K; K=${K%$'\r'}; echo; if [ ${#K} -eq 74 ]; then printf '%s\n' "$K" | ssh root@$N1 k3s kubectl -n flux-system create secret generic sops-age --from-file=age.agekey=/dev/stdin; else echo "got ${#K} chars, expected 74: nothing changed"; fi; unset K
```

**3. Tunnel token (owner, after the `cloudflare` workspace applied `tunnel.tf`).** The output is sensitive and the
state is remote, so `terraform output` cannot read it locally: read it from the HCP Terraform API with the token
`terraform login` stored, straight into a SOPS file:

```bash
F=clusters/hetzner/cloudflared/cloudflared-token.secret.yaml
T=$(jq -r '.credentials["app.terraform.io"].token' ~/.terraform.d/credentials.tfrc.json)
tfc() { printf 'Authorization: Bearer %s\n' "$T" | curl -sSf -H @- "https://app.terraform.io/api/v2$1"; }
WS=$(tfc /organizations/FlamaCorp/workspaces/cloudflare | jq -r .data.id)
OUT=$(tfc "/workspaces/$WS/current-state-version-outputs" | jq -r '.data[] | select(.attributes.name == "hetzner_tunnel_token") | .id')
[ -n "$OUT" ] && tfc "/state-version-outputs/$OUT" | jq -j '.data.attributes.value // empty' \
  | kubectl create secret generic cloudflared-token -n cloudflared --from-file=TUNNEL_TOKEN=/dev/stdin --dry-run=client -o yaml \
  | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F"
unset T OUT
grep -c 'TUNNEL_TOKEN: ENC\[AES256' "$F"   # 1. 0 or "No such file": rm -f "$F", check the apply ran, run again
```

Commit the file in a PR and merge (no kustomization lists it: Flux picks up every file under `clusters/hetzner`).

**4. NetBird (owner).** At https://app.netbird.io (its `Default` policy is already off):

1. Setup Keys -> Create Setup Key: name `hetzner-k3s`, Reusable off, Ephemeral off, auto-assigned group `k3s-hetzner`,
   expiry 7 days. Encrypt it from the clipboard (nothing is shown):

   ```bash
   F=clusters/hetzner/netbird/setup-key.secret.yaml
   read -rs NB_KEY   # paste the setup key, press Enter
   [ -n "$NB_KEY" ] && printf 'NB_SETUP_KEY=%s\n' "$NB_KEY" \
     | kubectl create secret generic netbird-setup-key -n netbird --from-env-file=/dev/stdin --dry-run=client -o yaml \
     | sops encrypt --filename-override "$F" --input-type yaml --output-type yaml /dev/stdin > "$F"
   unset NB_KEY
   grep -c 'NB_SETUP_KEY: ENC\[AES256' "$F"   # 1, else git checkout or rm the file and run again
   ```

   Commit in a PR and merge. The key is spent at enrolment (step 5); the peer identity then lives on the
   `netbird-state` volume.
2. The access policy is Terraform ([`terraform/netbird`](../terraform/netbird/README.md); the owner creates workspace
   `netbird` with env `NB_PAT` from NetBird service user `terraform` first): `owner-to-hetzner-k3s`, source
   `owner-devices`, destination group `k3s-hetzner` (the peer's own group), TCP 6443, one way. Group membership is in
   the same stack, by peer name: before re-enrolling, delete the old peer, so the new one gets the same name and
   the next apply picks it up. The peer runs with
   hostNetwork, so its NetBird IP lands on the node's loopback, where the API server listens. No NetBird Network or
   route: traffic for the routing peer's own private IP is not routed (only the other nodes answered), and the peer
   is pinned to one node by its state volume anyway, so routes to the other nodes add no availability.
   No login-expiration change: it applies only to peers added by SSO login, not by setup key.

**5. Flux (lead).** v2.9.6, source and kustomize controllers,
applied once by hand, then Flux manages itself (the patches and digest pins in `flux-system/kustomization.yaml` land
on its first apply, which restarts both controllers). Not `apply -k`: the encrypted Secrets in the folder fail kubectl
validation.

```bash
ssh root@$N1 k3s kubectl apply -f - < clusters/hetzner/flux-system/gotk-components.yaml
ssh root@$N1 k3s kubectl -n flux-system wait --for=condition=Available deploy --all --timeout=5m
ssh root@$N1 k3s kubectl apply -f - < clusters/hetzner/flux-system/gotk-sync.yaml
```

Upgrading Flux later (Renovate ignores `flux-system/`): regenerate the components, and in the same PR move `newTag`
and `digest` of both `images:` entries in `flux-system/kustomization.yaml` (index digest, as for kubectl in
[Upgrade k3s](#upgrade-k3s)). `tests/test_platform_hardening.py` fails while a tag differs from the generated file
or a controller pod falls outside Pod Security restricted, which `flux-system` enforces (a rejected pod would stop
Flux); a render error `testing value /rules/<n> failed` means the RBAC patch's rule moved: fix its index.

```bash
flux install --export --components=source-controller,kustomize-controller > clusters/hetzner/flux-system/gotk-components.yaml
```

**6. kubeconfig over NetBird (owner).** The CA is `~/.kube/hetzner-ca.crt`, which the Ansible k3s play writes from
the admin kubeconfig it fetches (it then deletes that kubeconfig: its `system:masters` client certificate cannot be
revoked); the token is `netbird/owner-admin` (90 days; revoke it as below). `ssh` writes it straight into a 0600
file that the kubeconfig names as `tokenFile` (kubectl reads it on every call), so it never sits in a variable or
argv. Renewing is that one `ssh` line again. The server is the peer's NetBird name; its certificate is the API
server's, which names `kubernetes`, hence `--tls-server-name`.

```bash
export KUBECONFIG=~/.kube/hetzner
# 1. Missing (the play fetches only when k3s rewrites its kubeconfig): the CA is public, read it over ssh:
# ssh root@$N1 cat /var/lib/rancher/k3s/server/tls/server-ca.crt > ~/.kube/hetzner-ca.crt
grep -c 'BEGIN CERTIFICATE' ~/.kube/hetzner-ca.crt
kubectl config set-cluster hetzner --server=https://hetzner-k3s.netbird.cloud:6443 --tls-server-name=kubernetes \
  --certificate-authority="$HOME/.kube/hetzner-ca.crt" --embed-certs
(umask 077; ssh root@$N1 k3s kubectl -n netbird create token owner-admin --duration=2160h > ~/.kube/hetzner-token)
wc -c < ~/.kube/hetzner-token   # several hundred bytes; 0 means the ssh failed: run it again
kubectl config set-credentials owner-admin && kubectl config set users.owner-admin.tokenFile "$HOME/.kube/hetzner-token"
kubectl config set-context hetzner --cluster=hetzner --user=owner-admin && kubectl config use-context hetzner
chmod 600 ~/.kube/hetzner
# macOS nc -G does not time out on dropped packets; GNU timeout does.
for p in 6443 10250 22; do timeout 4 nc -z hetzner-k3s.netbird.cloud $p && echo "$p open" || echo "$p closed"; done
# expect 6443 open, 10250 and 22 closed
```

Renew before the 90 days run out: the same `ssh` token line. Revoke every token at once with
`kubectl -n netbird delete sa owner-admin`; your own access ends too. Flux recreates the account within its interval
(up to 10 minutes; `sudo k3s kubectl get sa -n netbird owner-admin` over `ssh` on node-1 shows when), then mint a new
token over `ssh` (node-1, as above) and rewrite `~/.kube/hetzner-token`. Grant no rights in namespace `netbird`.

**7. Checks (lead).** With `KUBECONFIG=~/.kube/hetzner`:

```bash
flux get sources git; flux get kustomizations   # main@sha1:<merge commit>, READY True
kubectl get nodes -L role                       # 3 Ready
kubectl -n cloudflared get pods -o wide         # 2/2 Running, one on node-1, one on node-2
kubectl -n cloudflared logs -l app=cloudflared --prefix | grep 'Registered tunnel connection' | cut -d' ' -f1 | sort | uniq -c   # 4 per pod
kubectl -n observability get pods -o wide       # alloy and log-retention: one each per node, db-1 included
kubectl -n data get pods,jobs -o wide           # mysql-0 and postgres-0 Running on db-1; both bootstrap Jobs Complete
kubectl -n data get cronjob db-backup           # SUSPEND True
kubectl get pv -o custom-columns=NAME:.metadata.name,CLAIM:.spec.claimRef.name,NODE:.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0],PATH:.spec.hostPath.path
# data-mysql-0 and data-postgres-0 on db-1 under /var/lib/rancher/k3s/storage; netbird-state on an app node
ssh root@<db-1 public IPv4> findmnt -no SOURCE /var/lib/rancher/k3s/storage   # /dev/sdb, the volume
```

Cloudflare: Zero Trust -> Networks -> Tunnels -> `hetzner-k3s` is HEALTHY with 2 connectors. Grafana Cloud, Explore:
`sum by (instance) (up{job=~"node|cadvisor"} == 1)` is 2 for each of node-1, node-2, db-1;
`container_fs_limit_bytes{instance="db-1", id="/"}` has a `/dev/sdb` series (the volume) next to the root disk;
`log_retention_last_success_timestamp_seconds` has one series per node.

**8. Alert rules (owner or lead, once, after this PR merges).** `NodeMetricsAbsent` (rule group `node-memory`) and
`LogRetentionStale` (`log-retention`) are per node since INFRA-171; apply both files as in [Memory alerts](#memory-alerts)
(`api PUT .../rule-groups/node-memory grafana/node-memory.rules.json` and `.../rule-groups/log-retention
grafana/log-retention.rules.json`). The memory rules were already `by (instance)`. A node retired on purpose keeps `NodeMetricsAbsent` firing for a day and `LogRetentionStale` for up to 7
days: silence them then.
