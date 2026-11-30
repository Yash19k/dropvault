<h1 align="center">DropVault</h1>

<p align="center">
  Share files with links that expire. Serverless on AWS: upload big files in resumable parts, share by
  email, link or QR code, choose how long each link works and how many downloads it allows, see who
  downloaded what, and turn links off at any time.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0e6b5e" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/AWS-Lambda%20%C2%B7%20S3%20%C2%B7%20DynamoDB-0e6b5e" alt="AWS">
  <img src="https://img.shields.io/badge/IaC-Terraform-0e6b5e" alt="Terraform">
  <img src="https://img.shields.io/badge/web-React%2019%20%C2%B7%20Vite%20%C2%B7%20Tailwind%204-0e6b5e" alt="React">
</p>

<p align="center">
  <img src="assets/screenshots/files-light.png" alt="DropVault file list" width="860">
</p>

## Features

- **Direct-to-S3 uploads, any size.** The browser uploads straight to S3 with presigned URLs and live
  progress. Files over 100 MB go up in parts, four at a time, with automatic retries. You can pause an
  upload and resume it later, even after closing the tab, by adding the same file again.
- **Preview any file in the app** without downloading it: videos and audio in the browser's full player
  (seek, speed, full screen), images with zoom and rotate, PDFs, Markdown rendered with an outline of its
  headings, CSV as a table, formatted JSON, and any text or code file with line numbers. Media streams
  straight from S3; uploaded HTML and SVG are only ever shown as source, never run.
- **You choose how long links work:** 15 minutes, 1 hour (default), 6 hours, 1 day, 7 days or never.
- **Download limits (optional):** a link can stop after 1, 3, 5, 10 or 25 downloads. Limited links show a
  Download button first, so email scanners and chat previews don't use up a one-time link.
- **Share by email, link or QR code.** Each email recipient gets their own short link (Amazon SES), or copy
  a link, or show a scannable QR code. Every link redirects to a fresh download. Share by email switches
  itself on once SES has production access (see `email_sharing`), so a new deploy never offers an email
  button that can only reach verified addresses.
- **Download stats.** See every link for a file, how many times each was used and when, and who (for
  email shares) has downloaded it.
- **Turn links off,** one at a time or all of a file's links at once, without deleting the file.
  Deleting the file also removes its links.
- **Storage quota per user** (10 GB by default), shown as a usage bar and enforced on the server.
- **Unfinished uploads clean themselves up** after a day, in DynamoDB and in S3.
- **Clear dead-link pages.** Someone opening an expired or turned-off link sees a short page that says
  so (and when it expired), not a raw storage error.
- **Simple accounts.** Name, email and password; change your password from the sidebar. Sessions renew
  automatically for up to 30 days.
- **Abuse protection:** rate limits on sign-in (per account and per network), sign-up, uploads, links and
  share emails, upload sizes fixed by the server, and security headers (CSP, HSTS, no framing) on every page.
  Wrong-password lockouts count per account *and network*, so a stranger can't lock you out of your own account.
- **Admin panel** at `/admin` for the people you choose: totals and charts of sign-ups, uploads, links
  and downloads; every account, file and link, searchable and exportable as CSV; make admins, suspend
  accounts, set someone's storage limit, reset passwords, sign people out everywhere, delete accounts,
  files and links; an activity feed with an audit log of every admin action; and a **Health** page that
  checks every part of the system live (API, Lambda functions, tables, storage, email, encryption, upload
  cleanup, alarms) and shows traffic, errors, latency and recent errors from the logs.
- **Analytics** in the admin panel: who is online right now, visits and time spent against the previous
  period (24 hours, 7, 30 or 90 days, in your time zone), an activity heatmap, engagement, devices and
  browsers, uploads, links and downloads, a visit-to-download funnel, weekly retention and the most active
  accounts. The Users page shows who is online and when each account was last seen. It's fed by a small
  heartbeat from every open tab; no IP addresses are stored and bots are ignored.
- **Deploy guide** at `/deploy`: a step-by-step walkthrough for deploying your own copy with Terraform
  (account safety, tools, settings, deploy, admin account, checks, troubleshooting, costs, teardown), with
  an interactive map of every AWS resource it creates.
- **A real 404 page** for unknown addresses, with a way back to the home page.
- **Light and dark mode**, following your system setting or chosen manually.
- **Encryption at rest:** SSE-S3 by default, or one KMS key for the app, or one KMS key **per user**.
- **One-command deploy** with Terraform, and a **fully offline mode** using LocalStack.
- **Tested and monitored:** pytest suite against a mocked AWS, GitHub Actions CI, and email alerts: any
  error in the logs, a health check every 5 minutes (it emails when something breaks and when it's fixed),
  CloudWatch alarms and failed deploys.

| Light | Dark |
| --- | --- |
| <img src="assets/screenshots/landing.png" alt="Landing page"> | <img src="assets/screenshots/files-dark.png" alt="Files in dark mode"> |
| <img src="assets/screenshots/qr-dark.png" alt="QR code popup"> | <img src="assets/screenshots/mobile.png" alt="Mobile layout" width="260"> |

## Architecture

```
                        ┌──────────────────────────┐
  Browser ──────────────► Amplify Hosting          │  React app (static)
     │                  └──────────────────────────┘
     │ REST, Bearer token
     ▼
  API Gateway (REST) ───► Lambda: auth-service ─────► DynamoDB: users
     │                    (sign-up, login, userinfo, refresh)
     │
     │  Lambda authorizer: checks the token (and that the account is still active),
     │  result cached 5 min
     │
     ├──────────────────► Lambda: upload (+ parts), complete, list, download, share, delete
     │                        ├──► DynamoDB: files (files, links, usage; 2 indexes)
     │                        ├──► S3 (private bucket, SSE-S3 or SSE-KMS)
     │                        ├──► KMS (optional per-user keys)
     │                        └──► SES (share emails)
     │
     ├──────────────────► Lambda: qr-link  links, stats, turn off; public /v1/d/{code}
     │
     ├──────────────────► Lambda: presence  public heartbeat ──► DynamoDB: analytics
     │
     └──────────────────► Lambda: admin  /v1/admin/*, admins only: both tables, S3, CloudWatch

  Browser ── presigned PUT (or parts) / GET ──► S3   (file bytes never go through Lambda)

  DynamoDB TTL removes an unfinished upload ──stream──► Lambda: cleanup ──► S3 (abort / delete)
  CloudWatch alarms (Lambda errors, API 5xx) ──► SNS ──► your email
  ERROR lines in the logs, health check every 5 min ──► Lambda: monitor ──► SNS
```

Protected routes run a **Lambda authorizer** before the file Lambdas. With the built-in auth service it
verifies the token's signature itself and then reads the account, so a deleted, suspended or signed-out
account is turned away; with an external `auth_endpoint` it asks that service's `/v1/userinfo`. API
Gateway caches the answer per token, so most requests skip it entirely.

## Project structure

```
.
├── endpoints/                 Python 3.13 Lambda handlers (one folder per function)
│   ├── common/python/         shared code, deployed as a Lambda layer: auth, accounts (roles),
│   │                          api, storage, deletion, links, usage (quota), stats, tokens, ...
│   ├── auth-service/          sign-up, sign-in, userinfo, refresh (PBKDF2 passwords, HMAC tokens)
│   ├── authorizer/            API Gateway authorizer: checks the token in front of every file route
│   ├── upload-file/           start an upload (single PUT or multipart) + presigned part URLs
│   ├── complete-upload/       finish an upload, count it against the quota, mark it READY
│   ├── get-user-files/        list the caller's files and storage usage (DynamoDB index, no scan)
│   ├── download-file/         presigned GET URL (1 hour)
│   ├── share-file/            email one short link per recipient via SES
│   ├── delete-user-file/      delete the object (or abort the upload), its record and its links
│   ├── qr-link/               short links: create, list with stats, turn off, public redirect
│   ├── admin/                 the admin panel's API (admins only, audit-logged), health checks, analytics
│   ├── presence/              public heartbeat from every open tab (online now + analytics)
│   └── cleanup/               remove abandoned uploads from S3 (DynamoDB stream)
├── tests/                     pytest suite, runs against a mocked AWS (moto)
├── .github/workflows/ci.yml   lint + tests, terraform fmt/validate, web build
├── terraform/                 all AWS infrastructure
│   ├── deploy.sh              terraform apply → build web app → publish to Amplify / S3
│   ├── auth.tf  qr.tf         the auth and links Lambdas, their routes and the users table
│   ├── authorizer.tf          the Lambda authorizer + CORS on API Gateway's own errors
│   ├── admin.tf               the admin Lambda, its own IAM role and its /v1/admin route
│   ├── apigateway.tf          REST API, routes, CORS
│   ├── lambda.tf  layers.tf   file Lambdas + the shared code and jsonschema layers
│   ├── s3.tf  dynamodb.tf     storage, CORS, lifecycle; table, indexes, TTL, stream
│   ├── cleanup.tf             stream → cleanup Lambda for abandoned uploads
│   ├── analytics.tf           the analytics table (visits per tab per day, TTL)
│   ├── monitoring.tf          alerts: monitor Lambda, log subscriptions, schedule, alarms → SNS (→ alert_email)
│   ├── kms.tf  ses.tf         encryption modes, sender email identity
│   ├── web.tf                 Amplify Hosting or S3 + CloudFront
│   └── terraform.tfvars.example
├── web/                       React 19 + Vite + Tailwind CSS 4 front end
│   └── src/
│       ├── pages/             Landing, Login, SignUp, HowItWorks, DeployGuide (+ deploy-guide/), NotFound,
│       │                      dashboard/Files, dashboard/DashboardLayout, admin/ (Overview, Analytics,
│       │                      Users, UserDetail, Files, Links, Activity, Health, System)
│       ├── components/        UI primitives, toasts, auth layout
│       ├── context/           AuthContext (session + automatic token renewal)
│       ├── api/               auth and file API clients
│       ├── lib/               presence heartbeat, feature switches (GET /v1/features)
│       └── theme.jsx          light / dark / system theme
├── local/                     offline stack: LocalStack + a local API server running the real Lambdas
└── postman/                   API collection (sign up → upload → share → QR → delete)
```

## Getting started

### Option 1: run it offline (no AWS account)

Needs Docker Desktop, Python 3 (`pip install boto3 jsonschema`) and Node 20+.

```powershell
powershell -ExecutionPolicy Bypass -File local\start.ps1
```

This starts LocalStack (S3, DynamoDB, KMS, SES in Docker), a local API on `http://localhost:4000` that runs
the real Lambda handlers, and the web app on `http://localhost:3001`. Add `-AdminEmail you@example.com` and
sign up with that address to get the admin panel at `http://localhost:3001/admin`. Emails are captured, not sent; read
them at `http://localhost:4566/_aws/ses`. Details in [local/README.md](./local/README.md).

### Run the tests

No AWS account or Docker needed: the tests run the real Lambda handlers against
[moto](https://github.com/getmoto/moto), an in-memory AWS.

```bash
python -m venv .venv && .venv/Scripts/activate      # Windows; on macOS/Linux: source .venv/bin/activate
pip install -r requirements-dev.txt
ruff check .        # lint
pytest              # tests
```

GitHub Actions runs the same checks, plus `terraform fmt`/`validate` and the web build, on every push.

### Option 2: deploy to AWS

Needs Terraform ≥ 1.5, the AWS CLI with credentials (`aws configure`), Python 3, Node 20+ and bash
(Git Bash on Windows).

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # set aws_region and sender_email
bash deploy.sh
```

`deploy.sh` runs `terraform apply`, builds the web app with the new API URL baked in, publishes it and
prints both URLs:

```
Web app : https://main.<app-id>.amplifyapp.com
API     : https://<api-id>.execute-api.<region>.amazonaws.com/dev
```

After the first deploy, AWS emails `sender_email` a verification link. Click it, or sharing by email won't work.

To use the admin panel, put your email in `admin_emails` in `terraform.tfvars`, deploy, then run
`bash terraform/admin-account.sh`. It creates that account (or resets its password, if you ever lose it) and
prints a temporary password: sign in with it and change it under your name in the sidebar. **Admin** then
appears in the sidebar; `terraform output admin_url` prints the link. Owner addresses can't be signed up for on
the website, because without email verification whoever registered the address first would become an admin;
the script needs AWS credentials for the account instead.

Run `bash deploy.sh` again after any change. To remove everything (S3 objects included):

```bash
terraform destroy -var-file=terraform.tfvars
```

### Configuration

The main `terraform.tfvars` settings (see [the example](./terraform/terraform.tfvars.example) for all of them):

| Variable | Default | Purpose |
| --- | --- | --- |
| `aws_region` | `eu-west-1` | Region for everything |
| `sender_email` | - | Address share emails come from (verified by SES on first deploy) |
| `web_hosting` | `amplify` | `amplify`, or `cloudfront` (S3 + CloudFront; new AWS accounts must be verified by AWS Support first) |
| `kms_mode` | `s3` | `s3` (SSE-S3, free), `shared` (one KMS key), `per_user` (one KMS key per user) |
| `auth_endpoint` | `""` | Empty = built-in auth service. Or the URL of an external one |
| `display_name` | `DropVault` | Product name used in share emails |
| `email_sharing` | `auto` | Share by email in the web app. `auto` turns it on once AWS grants SES production access (checked at most every 10 minutes); `on` / `off` force it |
| `allowed_origins` | `["http://localhost:3001"]` | Extra origins allowed to upload to S3 (the hosted app is always allowed) |
| `user_quota_bytes` | `10737418240` (10 GiB) | Storage each user may use. `0` = unlimited |
| `admin_emails` | `[]` | Owner admins: they get the admin panel and can't be demoted, suspended or deleted from it. They can make other users admins there |
| `alert_email` | `""` | Email for alerts: log errors, health check problems, alarms, failed deploys (AWS sends a confirmation link first) |
| `health_check_minutes` | `5` | How often the monitor runs the health check. `0` = off |
| `alert_cooldown_minutes` | `15` | At most one error email per function in this time (the next one says how many were held back) |
| `alert_utc_offset` | `+00:00` | Time zone of the times in alert emails, e.g. `+05:30` |
| `authorizer_cache_seconds` | `300` | How long API Gateway remembers a valid token |
| `api_throttle_rate`, `api_throttle_burst` | `50`, `100` | API Gateway throttling per route (requests/second, burst) |
| `login_attempts_per_ip`, `login_failures_per_account` | `100`, `10` | Sign-in attempts per IP, and wrong passwords per account from one network, per 15 minutes |
| `signups_per_ip` | `20` | New accounts per IP per hour |
| `uploads_per_hour`, `max_pending_uploads` | `300`, `50` | Uploads a user may start per hour / have unfinished at once |
| `share_emails_per_day` | `50` | Share emails per user per day |
| `links_per_hour` | `200` | Short links per user per hour |
| `presence_per_ip` | `240` | Analytics heartbeats one IP may send per 10 minutes (an open tab sends about 20) |
| `bash_bin`, `python_bin` | `/bin/bash`, `python3` | On Windows: `C:/Program Files/Git/bin/bash.exe` and `python` |

## API

All routes are under `/v1`. File routes need `Authorization: Bearer <id_token>` (checked by the
authorizer), and the `{user_id}` in the path must be the caller's own. A ready-made [Postman collection](./postman/DropVault.postman_collection.json)
saves the token and IDs for you.

**Auth**

| Request | Response |
| --- | --- |
| `POST /users` `{full_name, email, password}` | `201 {user_id, email, id_token, access_token, refresh_token, expires_in, role}` |
| `POST /login` `{email, password}` | `200 {id_token, access_token, refresh_token, expires_in, role}` (`403` if suspended) |
| `GET /userinfo` | `200 {user_id, name, email}` |
| `POST /refresh-token` `{refresh_token}` | `200` new tokens |
| `POST /password` `{current_password, new_password}` (Bearer access token) | `200` new tokens; every other session ends |
| `POST /logout` `{access_token}` or `{refresh_token}` (or Bearer) | `200`, ends every session |
| `GET /features` (public) | `{email_sharing: true\|false}`: which optional features the web app should show |
| `POST /presence` (public) | heartbeat from an open tab (anonymous browser id, or the signed-in account) |

**Files**

| Request | Response |
| --- | --- |
| `GET /users/{user_id}/files` | `{user_files: [{file_id, file_name, content_type, size, uploaded_at, status, download_count, resumable?}], usage: {used_bytes, quota_bytes}}` |
| `POST /users/{user_id}/files` `{file_name, content_type, size}` | `201` with `upload_type: "single"` → `{file_id, upload_url, upload_headers}`, or `"multipart"` (over 100 MB) → `{file_id, part_size, part_count}`. `size` is required and binding: the upload URLs only accept exactly that many bytes. `413` if it won't fit in the quota (unfinished uploads count), `429` with too many unfinished uploads |
| `PUT {upload_url}` (straight to S3) | single uploads: the file bytes, same `Content-Type`, plus `upload_headers` |
| `POST /users/{user_id}/files/{file_id}/parts` `{part_numbers, include_uploaded?}` | multipart: `{urls: {"1": url, ...}, uploaded_parts?}`. PUT each part's bytes to its URL |
| `POST /users/{user_id}/files/{file_id}/complete` | `{file_id, size, status: "READY"}` (`409 {missing_parts}` if parts are missing, `413` over quota) |
| `GET /users/{user_id}/files/{file_id}/download` | `{download_url}` (1 hour) |
| `POST /users/{user_id}/files/{file_id}/share` `{share_with: [emails], expires_in, max_downloads}` | `201 {file_id, file_name, status, expires_at, max_downloads}`, emails each person their own link |
| `POST /users/{user_id}/files/{file_id}/qr` `{expires_in, max_downloads, channel}` | `201 {short_url, expires_at, max_downloads}` |
| `GET /users/{user_id}/files/{file_id}/links` | `{links: [{code, url, channel, recipient, created_at, expires_at, max_downloads, downloads, last_downloaded_at, status}], download_count}` |
| `DELETE /users/{user_id}/files/{file_id}/links/{code}` | turns off that one link |
| `DELETE /users/{user_id}/files/{file_id}/qr` | `{file_id, links_revoked_at}`, turns off every link to the file made so far |
| `GET /d/{code}` (public) | `302` to a fresh download; for links with a download limit, a page with a Download button; or a "not found", "expired", "turned off" or "limit reached" page |
| `POST /d/{code}` (public) | the Download button: counts one download, then `303` to the file |
| `DELETE /users/{user_id}/files/{file_id}` | `{file_status: "DELETED"}` |

**Admin** (the caller must be an admin; every change is written to the audit log)

| Request | Response |
| --- | --- |
| `GET /admin/overview` | totals, 90 days of daily sign-ups / uploads / links / downloads, storage by file type, top users, link statuses, recent activity |
| `GET /admin/users` | every account: role, suspended, files, storage used and limit, links, downloads, sign-ins |
| `GET /admin/users/{user_id}` | one account with its files, links and activity |
| `PATCH /admin/users/{user_id}` `{role?, suspended?, quota_bytes?}` | `role` is `"admin"` or `"user"`; `quota_bytes` is bytes (`0` = no limit) or `null` (the default) |
| `POST /admin/users/{user_id}/signout` | ends every session of the account |
| `POST /admin/users/{user_id}/password` | `{temporary_password}`, and ends every session |
| `DELETE /admin/users/{user_id}` | deletes the account, its files and links |
| `GET /admin/files`, `GET /admin/links` | every file (with owner and links) / every link (with status and downloads) |
| `GET /admin/files/{file_id}/download` | `{download_url}` (5 minutes) |
| `DELETE /admin/files/{file_id}`, `DELETE /admin/files/{file_id}/links`, `DELETE /admin/links/{code}` | delete a file, turn off its links, turn off one link |
| `GET /admin/activity` | the latest 500 events: sign-ups, uploads, shares, downloads, admin actions |
| `GET /admin/analytics?range=24h\|7d\|30d\|90d&tz=<minutes>` | visits, time spent, heatmap, devices, product usage, funnel, retention and top accounts, against the previous period |
| `GET /admin/analytics/live` | who is online right now |
| `GET /admin/health?range=1h\|24h\|7d` | `{status, checks, api, functions, errors, alarms}`: live checks of each part, CloudWatch traffic for the range, recent log errors |
| `GET /admin/system` | configuration and record counts |

Admins can't change their own role, suspend, sign out, reset or delete their own account, or an owner
admin's (`400` / `403`), so the panel can't lock everyone out.

Requests over a rate limit get `429 {message, retry_after}` with a `Retry-After` header.

`expires_in` is one of `900`, `3600`, `21600`, `86400`, `604800` (seconds) or `"never"`. It defaults to
`3600`. `expires_at` is a Unix timestamp, or `null` for links that never expire. `max_downloads` is
1 to 1000, or `null` (the default) for unlimited. `channel` is `"link"` or `"qr"` (shown in the stats).
Link `status` is `active`, `expired`, `revoked`, `limit_reached` or `file_missing`.

Files are stored at `s3://<bucket>/{user_id}/{file_id}/{file_name}`.

## How it works

**Accounts and sessions.** Passwords are hashed with PBKDF2-SHA256 (200,000 rounds). Tokens are
HMAC-SHA256 signed and carry their own expiry, so the server stores no sessions. ID and access tokens last
1 hour and refresh tokens 30 days. The web app renews tokens a minute before they expire, and again when
a tab wakes from sleep. Every token carries the account's `token_version`; signing out (or an admin
suspending the account, resetting its password or signing it out) bumps it, which ends every session on
every device within one authorizer cache period.

**Admin panel.** An admin is an account with `role: "admin"` in the users table, or one listed in
`admin_emails` (an owner admin). The sign-in response tells the web app the role so it can show the
admin menu, but the admin Lambda checks the users table again on every request, so removing someone's
role takes effect at once. It has its own IAM role, the only one allowed to scan the tables, read other
people's accounts and read CloudWatch. Each change and each download of someone else's file is written to
an `AUDIT#` item (kept for a year) and shown in the activity feed. Most numbers are worked out from the
records themselves; downloads per day come from small daily counters (`STATS#<date>`), so they start
counting when the admin panel is deployed. The admin views read whole tables, which is fine for tens of
thousands of files; beyond that they would need pre-computed totals.

**Analytics.** Every page of the web app sends a heartbeat (`POST /v1/presence`) every 30 seconds while
its tab is open and in use. Each tab gets one item per UTC day in the analytics table (`D#<day>` / tab
id) holding the seconds it was active in each 5-minute slot, plus its pages, device and browser. Visitors
who aren't signed in are counted by a random browser id; no IP addresses are stored, bots are ignored, and
heartbeats are rate limited per IP. Download counters are also kept per hour, for the 24-hour view.

**Health.** `GET /admin/health` runs every check in parallel when the page opens (and every minute while
it stays open): the API Gateway stage, each Lambda function's state, both tables (status, TTL, stream, a
timed read), the bucket (reachable, encrypted, public access blocked), the SES sender (verified, sandbox
or production, daily quota), the KMS key(s), the cleanup trigger and the alarms. Each check is OK, needs
attention, failing, or unknown when it couldn't run, and the page rolls them up into one status. It
also reads CloudWatch for the chosen range (requests, 4xx/5xx, p90/p99 latency, per-function errors,
throttles and timings) and the most recent errors in the functions' logs. Its IAM permissions are
read-only and limited to this app's resources wherever AWS allows.

**Alerts.** Set `alert_email` and confirm the link AWS sends; everything below then reaches your inbox
through one SNS topic (`monitoring.tf`, code in `endpoints/admin/src/monitor.py`):

- **Errors in the logs.** Each function's log group passes its `ERROR` lines, timeouts and runtime crashes
  to the monitor Lambda within seconds, which emails the error with its cause (`MessageRejected: Email
  address is not verified.`) and a link to the log stream. This catches errors the code turned into a 500,
  which Lambda's own `Errors` metric never counts. At most one email per function per
  `alert_cooldown_minutes`; the next one says how many errors were held back. Turned-away sign-ins
  (the authorizer's `Unauthorized`) are skipped.
- **Health check every `health_check_minutes`.** The Health page's checks, plus three requests from
  outside: the website must answer, a signed-in API route must say 401 without a token, and an unknown
  download link must say 404 (the links Lambda and DynamoDB). A failure is emailed at once, a warning
  once it shows up twice in a row, and you get another email when it's fixed.
- **CloudWatch alarms:** Lambda errors, API 5xx, a 4xx spike (alarm and OK emails).
- **Deploys.** `deploy.sh` emails the topic if it stops with an error, and runs the health check at the end.

Send yourself a test: `aws lambda invoke --function-name enclave-dev-monitor --cli-binary-format
raw-in-base64-out --payload '{"action": "test"}' out.json`.

**Uploads.** Files up to 100 MB go up in one presigned PUT. Bigger files use an S3 multipart upload: the
API picks a part size (at least 16 MB, and big enough to stay within S3's 10,000 parts), the browser
fetches presigned URLs for the parts in batches and sends four parts at a time, retrying each one up to
four times. `complete` lists the parts S3 received and stitches them together. The browser remembers the
upload in `localStorage`, so adding the same file again (same name, size and date) asks S3 which parts
it already has and sends only the rest.

**Storage quota.** Each user has a usage counter in the files table (`USAGE#<user_id>`). A file counts
once its upload completes, using the size S3 actually stored, and the check-and-add is one conditional
DynamoDB update, so parallel uploads can't sneak past the limit together. A file that doesn't fit is
deleted and the API returns `413`. Deleting a file subtracts its size. Counters for existing accounts
are built from their files the first time they're needed.

**Abandoned uploads.** A new file record carries a `ttl` one day out (pushed back while parts keep
arriving), which `complete` removes. If the upload is never finished, DynamoDB TTL deletes the record,
the deletion appears on the table's stream, and the `cleanup` Lambda (filtered to exactly those events)
aborts the multipart upload or deletes the partial object. An S3 lifecycle rule also aborts multipart
uploads left incomplete for a day.

**Listing without scanning.** The files table has two sparse indexes: `user-files` (user → files) and
`file-links` (file → links). Only file items have `user_id` and only link items have `target_file_id`, so
each index holds exactly what its queries need, and no request reads other users' items.

**Short links.** Email shares, copied links and QR codes all use short links. A presigned S3 URL
is about 1,500 characters (too dense for a QR code), and it stops working when the Lambda's temporary
credentials expire, after a few hours at most. So the app stores a 12-character code in DynamoDB instead
(`common/python/links.py`), and each visit to `/d/{code}` gets a fresh 5-minute download URL. This is
what makes long and never-expiring links work. Email shares create one link per recipient.

Each link record keeps its channel, recipient, expiry, optional download limit and download stats.
Downloads are counted with a conditional update (`downloads < max_downloads`), so two people can't both
take the last download. Links with a limit answer `GET` with a page holding a Download button (a `POST`),
because mail scanners and chat apps open links by themselves. DynamoDB TTL deletes a link record 30 days
after it expires, so its stats stay visible for a while. Turning one link off sets `revoked_at` on it;
turning all of a file's links off stamps `links_revoked_at` on the file, and links created before that
moment stop working.

**Encryption (`kms_mode`).** `s3` uses SSE-S3 (AES-256, free). `shared` sets one customer-managed KMS
key as the bucket default (about $1/month). `per_user` creates one KMS key per user on their first
upload (about $1/user/month), so one user's files can't be decrypted with another user's key. Key
creation uses a DynamoDB conditional write as a lock, so each user gets exactly one key.

## Cost

At personal or demo scale this runs for about **$0 to $1 a month**. Lambda, API Gateway and DynamoDB
on-demand are pay-per-request with free tiers, and S3 costs about $0.025 per GB-month. `per_user` KMS adds
about $1 per user per month. The CloudWatch alarms (one per Lambda plus two for the API) cost about
$0.10 each per month after the free 10. The monitor (a Lambda run every 5 minutes, a tiny on-demand
table, SNS emails) stays inside the free tiers.

## Capacity

What the default settings handle without any change (measured on the live deployment in ap-south-1, with
the account's default AWS quotas):

| Layer | Limit | What it means |
| --- | --- | --- |
| API Gateway throttling | 50 requests/s per route, bursts of 100 (`api_throttle_rate/burst`) | The ceiling. The busiest route (the file list) serves 50/s = 180,000 an hour; downloads through links another 50/s |
| Lambda | 1,000 concurrent executions; warm requests take 50 to 300 ms | Even at the throttle, every route together needs well under 100 concurrent executions |
| DynamoDB on-demand | thousands of reads/writes per second, no setup | Never the bottleneck here |
| S3 | file bytes go browser ↔ S3 directly | Upload/download speed and size don't load the API at all; only S3 transfer costs grow |
| SES | Sandbox: 200 emails a day, 1 per second. With production access (the live deployment has it): 50,000 a day, 14 per second | In the sandbox, the first limit you'd hit (share by email stays hidden there with `email_sharing = auto`). Copy link and QR have no such limit |
| Admin panel | reads whole tables | Fine up to about 50,000 files and links; beyond that it needs pre-computed totals |

A signed-in person doing normal work (opening the app, uploading, sharing) makes a request every 10 to 30
seconds while active, so the defaults comfortably serve **about 1,000 people active at the same moment**,
which is typically **10,000 to 20,000 daily users** and many more registered accounts. Raise
`api_throttle_rate`/`api_throttle_burst` (AWS allows 10,000/s per account by default) and request SES
production access to go further; nothing else in the design changes until hundreds of requests per second.

## Security notes

- Every bucket is private. Files are only ever reached through presigned URLs that expire within
  5 minutes (shared links) or 1 hour (your own downloads).
- A link set to **never** expire lets anyone who has it download the file until you turn its links off
  or delete the file. The app warns about this when you pick it.
- File routes are checked by the Lambda authorizer before any handler runs, and each handler also
  requires the path `user_id` to match the caller. A signed-out or suspended account's token can keep
  working for up to `authorizer_cache_seconds` (5 minutes) because API Gateway caches the authorizer's answer.
- Admins can see and download every file. Choose them carefully: downloads of other people's files are
  recorded in the audit log, and the people concerned aren't notified.
- Sign-in is rate limited: 10 wrong passwords from one network lock that network out of the account for
  the rest of a 15-minute window, and each IP gets 100 attempts per 15 minutes. Because the lockout is per
  (account, network), someone guessing wrong on purpose can't lock you out from your own network. Limits
  fail open: if their table can't be reached, requests go ahead rather than locking everyone out.
- Sign-up is intentionally simple: no email verification or MFA (20 sign-ups per IP per hour). For production
  use with untrusted users, add those or point `auth_endpoint` at a managed auth service.
- Upload sizes are fixed by the server: each presigned URL signs its exact `Content-Length`, so S3 refuses a
  bigger body, and unfinished uploads reserve their size against the quota. Users can't park extra data in S3.
- Previews never run uploaded code: HTML and SVG files (an SVG can carry a script) are served to the
  preview as plain text, so they show as source.
- Share emails are limited to 50 per user per day, so an account can't spam people from your verified sender
  (which would get SES sending suspended). User-supplied names and file names are escaped in emails.
- The web app sends a strict Content-Security-Policy (no inline scripts; network calls only to this API and
  the files bucket), HSTS, `X-Frame-Options: DENY` and `nosniff`. API answers are `Cache-Control: no-store`.
  Session tokens live in `localStorage`, which the CSP protects against injected scripts.
- Both DynamoDB tables have point-in-time recovery (any second of the last 35 days).
- New AWS accounts start in the **SES sandbox**, which only sends to verified addresses. Request
  production access in the SES console to email anyone.

## Roadmap

- [x] Multipart uploads (no 5 GB limit, pause and resume)
- [x] Turn shared links off before they expire
- [x] Choose how long each link works
- [x] Turn off a single link instead of all of a file's links
- [x] Download limits and download stats
- [x] Storage quota per user
- [x] Clean up abandoned uploads
- [x] Tests, CI and alarms
- [x] Admin panel with audit log
- [x] Admin analytics and "online now"
- [x] Deploy guide page
- [ ] Custom domain for the web app

## License

MIT. See [LICENSE](./LICENSE).
