# How To: DevOps (run and maintain Witbord)

This guide is for the person who keeps the live LMS up. Day-to-day school setup lives in [HOWTO_ADMIN.md](HOWTO_ADMIN.md).

The live site is one EC2 box in Cape Town (`af-south-1`). Postgres, Redis, the app, and nginx all run in Docker on that box. Course files live in S3. Cloudflare sits in front of `learn.witbord.com`.

| What | Where |
|------|--------|
| LMS | `https://learn.witbord.com` |
| App checkout on the server | `/opt/witbord-lms` |
| Secrets | `/opt/witbord-lms/deploy/.env` (never commit) |
| Origin TLS certs | `/opt/witbord-lms/deploy/certs/` |
| SSH user | `ubuntu` |
| SSH key on this Mac | `~/.ssh/witbord-pilot/witbord-pilot.pem` |
| Terraform | laptop, `deploy/terraform/` |
| Elastic IP | `terraform output -raw public_ip` |

Detailed checklists: [README.md](README.md), [AWS.md](AWS.md), [terraform/README.md](terraform/README.md), [CLOUDFLARE.md](CLOUDFLARE.md), [GITHUB_ACTIONS.md](GITHUB_ACTIONS.md), [SMOKE.md](SMOKE.md).

## Safety rules

These keep the live database, secrets, and certs on the disk.

1. Run `terraform` on your laptop. Do not run it on the server.
2. Before `terraform apply`, read the plan. It must **update in place**. If it says the instance will be **replaced** or **destroyed**, stop.
3. Keep `deploy/.env` and `deploy/certs/` on the server. They are gitignored.
4. Leave untracked files on the server. `git clean` can delete `.env` and certs.
5. Keep `ENCRYPTION_KEY` stable. Changing it breaks already-encrypted database fields.
6. `JWT_ENCRYPTION_KEY` must stay exactly 64 characters (`openssl rand -hex 32`).
7. Postgres lives on the EC2 root volume. A rebuilt instance starts empty unless you restore a backup.
8. Take a database dump and confirm a recent EBS snapshot before any risky change.

Terraform pins the AMI, ignores later AMI and `user_data` edits, enables termination protection, keeps the root volume if the instance is terminated, and sets `prevent_destroy`. Review every plan anyway.

## 1. SSH to the server

From your laptop:

```bash
# Keep the key readable
chmod 700 ~/.ssh/witbord-pilot
chmod 400 ~/.ssh/witbord-pilot/witbord-pilot.pem

ssh -i ~/.ssh/witbord-pilot/witbord-pilot.pem ubuntu@$(cd deploy/terraform && terraform output -raw public_ip)
```

If SSH times out, your public IP probably changed. Continue at [Update SSH access after your IP changes](#6-update-ssh-access-after-your-ip-changes).

If the host key changed after a rebuild, confirm you are connecting to the Elastic IP, then accept the new key.

On the server, day-to-day commands run from the app checkout:

```bash
cd /opt/witbord-lms
```

## 2. Check that production is healthy

From your laptop:

```bash
curl -sI https://learn.witbord.com/login | head -5
# Expect HTTP/2 200 or a redirect to login
```

On the server:

```bash
cd /opt/witbord-lms
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env ps
```

`web`, `jobs`, `postgres`, `redis`, and `nginx` should be `Up`. Then open `https://learn.witbord.com/login` and confirm the Witbord login page.

Full checklist: [SMOKE.md](SMOKE.md).

| Symptom | First check |
|---------|-------------|
| Cloudflare **521** | Origin is down. SSH in and run `docker compose ... ps`. Restart the stack if needed. |
| Login page loads, CSS is missing, background is white | Brand CSS was lost when the web container was recreated. Regenerate it ([section 5](#5-regenerate-theme-css)). |
| Site loads, mail never arrives | Check the mail queue ([section 15](#15-check-the-mail-queue)), then SES / SMTP. See also [SMOKE.md](SMOKE.md). |
| SSH timeout | Update `admin_cidr` from your laptop. |

## 3. Deploy a code change

Pushes to `main` deploy automatically only while the self-hosted runner is **Idle** in GitHub → Settings → Actions → Runners.

If the runner is offline, deploy by hand **on the server**:

```bash
cd /opt/witbord-lms
bash deploy/scripts/update.sh
```

Force an image rebuild:

```bash
WITBORD_FORCE_REBUILD=1 bash deploy/scripts/update.sh
```

`update.sh` pulls `origin/main`, rebuilds only when image paths changed, migrates, recreates `web` and `jobs`, regenerates brand CSS, and restarts nginx. It refuses to run without `deploy/.env`.

Run `update.sh` on the server, not on your laptop. The laptop has no production `.env`.

Register or replace the runner: [GITHUB_ACTIONS.md](GITHUB_ACTIONS.md). After an instance rebuild, register a **new** runner. Old runner credentials died with the disk.

## 4. Restart the app stack

On the server:

```bash
cd /opt/witbord-lms
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env restart
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env ps
```

If theme CSS 404s after a recreate, regenerate it next.

Logs:

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env logs web --tail 100
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env logs jobs --tail 100
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env logs nginx --tail 50
```

## 5. Regenerate theme CSS

Brand CSS is written **inside** the running `web` container. Use `exec`, not `run --rm`.

```bash
cd /opt/witbord-lms
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production web \
  bundle exec rails runner 'bc = Account.default&.brand_config; raise "no brand_config" unless bc; bc.save_all_files!; puts bc.md5'
```

Reload the login page and confirm the dark green background and Witbord logo.

Re-apply Witbord branding and the Ghana school tree (safe to re-run):

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production web \
  bundle exec rake witbord:setup
```

## 6. Update SSH access after your IP changes

SSH is limited to `admin_cidr` in `deploy/terraform/terraform.tfvars` on your laptop.

```bash
curl -s https://checkip.amazonaws.com
```

Put that address in `terraform.tfvars` as `x.x.x.x/32`, then:

```bash
cd deploy/terraform
terraform plan
```

The plan should change the security group (and nothing else destructive). Confirm the instance is **not** replaced, then:

```bash
terraform apply
```

## 7. Change infrastructure with Terraform

Do this on your laptop, in `deploy/terraform/`.

```bash
terraform plan
```

Accept the plan only when:

- the instance ID stays the same
- the plan does not replace or destroy `aws_instance.lms`
- any instance change is in-place (security group, tags, termination protection, volume flags)

Then `terraform apply`.

Useful outputs:

```bash
terraform output public_ip
terraform output instance_id
terraform output ssh_hint
```

Do not change `ami_id` unless you are doing a planned rebuild with a tested restore.

## 8. Back up the database and disk

Postgres is on the instance. S3 holds uploaded files. You need both a dump and a volume snapshot.

### Daily database dump to S3

On the server:

```bash
cd /opt/witbord-lms
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T postgres \
  pg_dump -U postgres canvas_production | gzip | \
  aws s3 cp - s3://witbord-files-prod/backups/canvas-$(date +%F).sql.gz
```

Confirm the object exists:

```bash
aws s3 ls s3://witbord-files-prod/backups/
```

### EBS snapshot

In AWS Console → EC2 → Volumes, snapshot the instance root volume. Keep at least one recent snapshot before deploys that rebuild the image or change the instance.

Copy `deploy/.env` and `deploy/certs/` to a private, offline location. They are not in git.

## 9. Restore after data loss

Use this only when the live database is gone or unusable.

1. Confirm you have a dump in `s3://witbord-files-prod/backups/` or a known-good EBS snapshot.
2. Bring up Postgres on a healthy instance with `deploy/.env` and certs restored.
3. Restore the dump into `canvas_production`.
4. Start the stack, regenerate theme CSS, then run [SMOKE.md](SMOKE.md).

A snapshot restores the whole disk, including Postgres, if the snapshot was taken while the instance was consistent. Prefer a snapshot **plus** a dump.

## 10. Stop or start the instance

From your laptop:

```bash
cd deploy/terraform
aws ec2 stop-instances --instance-ids "$(terraform output -raw instance_id)" --region af-south-1
aws ec2 start-instances --instance-ids "$(terraform output -raw instance_id)" --region af-south-1
```

The Elastic IP stays attached. Cloudflare DNS does not change. Stopping the instance also pauses the GitHub runner.

You still pay for disk, snapshots, and S3 while stopped. See [COST.md](COST.md).

## 11. Watch disk space

On the server:

```bash
df -h /
docker system df
```

The root volume is 60 GB. Image rebuilds and Docker layers fill it quickly. If a build fails with “no space left”, prune unused images **after** confirming the running stack is healthy:

```bash
docker image prune
```

Leave named volumes (`pg_data`, `redis_data`) in place.

## 12. First boot of a new box

Only for a planned rebuild. Follow [README.md](README.md):

1. Terraform apply from the laptop
2. SSH in
3. Clone to `/opt/witbord-lms`
4. Restore `deploy/.env` and `deploy/certs/`
5. `bash deploy/scripts/first_boot.sh`
6. Restore the database if this is a recovery, not a fresh pilot
7. Point Cloudflare at the Elastic IP if it changed
8. Register a new Actions runner
9. Smoke test

`first_boot.sh` creates the schema and the first admin from `CANVAS_LMS_ADMIN_EMAIL` / `CANVAS_LMS_ADMIN_PASSWORD` in `.env`. After a restore, use the restored admin login, not a newly invented password, unless you reset it on purpose.

## 13. Rotate or replace secrets

Edit `/opt/witbord-lms/deploy/.env` on the server, then recreate the app containers:

```bash
cd /opt/witbord-lms
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env up -d --force-recreate web jobs
```

Safe to rotate: SES SMTP password, first-boot admin password in `.env` (this does not by itself change an existing Canvas password), S3 is via the instance role.

Leave `ENCRYPTION_KEY` unchanged after the first boot. Leave `JWT_ENCRYPTION_KEY` at 64 characters.

## 14. Cloudflare and mail

- DNS, origin certs, SSL mode **Full (strict)**: [CLOUDFLARE.md](CLOUDFLARE.md)
- School hosts such as `knust.witbord.com`: [VANITY_DOMAINS.md](VANITY_DOMAINS.md)
- SES SMTP is in **eu-west-1**. Cape Town has the SES API but no SMTP hostname.
- Mail Manager SMTP usernames start with `inp-`. Those credentials must use the Mail Manager host from the SES CSV, not `email-smtp.eu-west-1.amazonaws.com`.
- `deploy/.env` lives on the server at `/opt/witbord-lms/deploy/.env`. It is not in the laptop checkout.

After replacing origin certs:

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env up -d nginx
```

## 15. Check the mail queue

SSH to the server, then run these from `/opt/witbord-lms`. Each Rails command takes about a minute.

```bash
ssh -i ~/.ssh/witbord-pilot/witbord-pilot.pem ubuntu@15.240.191.204
cd /opt/witbord-lms
```

### Invitation emails

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production web bundle exec rails runner '
Message.order(:id).each do |m|
  puts [m.id, m.to, m.workflow_state, m.subject, m.sent_at, m.dispatch_at, m.transmission_errors].inspect
end
'
```

| `workflow_state` | Meaning |
|------------------|---------|
| `staged` | Still waiting or retrying |
| `sent` | Canvas handed it to SMTP |
| `transmission_error` | Delivery failed |

### Retry jobs

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production web bundle exec rails runner '
Delayed::Job.where(tag: "MessageDispatcher::DeliverWorker#perform").order(:id).each do |j|
  puts [j.id, j.attempts, j.run_at, j.failed_at, j.last_error.to_s.lines.first].inspect
end
'
```

`run_at` is when Canvas will try again. `attempts` is how many times it has already tried.

### If the shell is already in `deploy/`

```bash
cd /opt/witbord-lms/deploy
docker compose -f docker-compose.prod.yml --env-file .env exec -T \
  -e RAILS_ENV=production web bundle exec rails runner '
Message.order(:id).each { |m| puts [m.id, m.to, m.workflow_state, m.sent_at].inspect }
'
```

## Related guides

- [HOWTO_ADMIN.md](HOWTO_ADMIN.md) — people, schools, courses, features
- [GHANA_ROLLOUT.md](GHANA_ROLLOUT.md) — school account tree
- [SMOKE.md](SMOKE.md) — go-live checks
