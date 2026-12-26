# 1. Host the server, database and audio on Railway

- **Status:** accepted
- **Decided:** 2026-11-05, during design (spec §2.1)
- **Deploy settings decided:** 2026-11-06, during the first deploy
- **Updated:** 2026-12-26. The trial ended and the server is on the Free plan, now $5 a month. The server code moved to its own repo. Sections below that describe the original decision keep the figures it was based on.

## Where it stands (2026-12-26)

- **Plan:** Railway Free since 2026-12-10, after the trial ran out and stopped the services. It doesn't expire and needs no card. The workspace is limited to 1 project, 3 services, 0.5 GB of RAM per service and a 500 MB volume.
- **Cost:** Railway raised the Free credit from $1 to $5 a month on 2026-12-04. Usage was $1.01 after 16 days, projected at $1.80 for the month. The Neon fallback isn't needed.
- **Code:** the server moved to a separate private repo, `light-server`, on 2026-12-24 and also serves a second tool. One shared service leaves a slot free under the 3-service limit. `server/` was removed from this repo on 2026-12-25.
- **Sleep:** the server and Postgres sleep when idle, since the conversion worker stopped polling the database every 2 seconds (PR #10). Waking the server took about 9 seconds.
- **Known problem:** the two sleep separately. If Postgres is asleep while the server is awake, the first request that needs the database can fail with a 500. Trying again after about 10 seconds works.

## Context

The server signs in to Audible, converts each book with `ffmpeg` into an `.m4b` file, and gives the phone a link to stream it. That shaped what the host had to do.

**It has to run a real container, not short-lived functions.**
- The first idea was Vercel "or a similar cloud host". Vercel was ruled out because its functions are cut off after a few minutes and don't keep files on disk.
- Converting a long book means downloading several hundred MB, decrypting it and uploading the result, which doesn't fit in one function call.

**The data moved off the server's disk.** The owner preferred a cloud database to a local SQLite file. Taking that further, the audio went into object storage too, so the server keeps nothing on its own disk and can be redeployed or moved without losing anything.

**Expected usage:**

| What | Estimate |
|---|---|
| Database | under 100 MB |
| Stored audio | about 3–10 GB |
| Streaming | about 2–10 GB a month |
| Server | runs `ffmpeg` for a few minutes per new book, idle otherwise |

**The owner asked three questions:**
1. Is Supabase overkill?
2. Can everything live in one hub, without giving up the right architectural pieces?
3. Is it free at this scale?

A research agent checked them against official pricing pages on 2026-11-04. Its findings are below.

## Options considered

| Option | Everything in one place? | Monthly cost (2026-11-04) | Why not chosen |
|---|---|---|---|
| **Railway** (server + Postgres + Bucket) | Yes | $5 flat on Hobby (estimated usage ≈ $3); free trial first | Chosen |
| Cloudflare (Workers Paid + Containers + R2) | Mostly | about $5–6 | Needs extra glue code, and SQLite or an outside Postgres such as Neon |
| Fly.io + Tigris | Mostly | about $1–2 with SQLite | Its managed Postgres is $38/month; the cheap version means dropping Postgres |
| Render free + Neon free + Cloudflare R2 | No, three providers | $0 | About a 1-minute wait when it wakes, and three accounts to manage |
| Supabase | Database only | Free, then $25/month Pro | See below |

**Supabase was overkill.**
- Its free plan rejects files over 50 MB, and a book is 150–400 MB, so it can't hold the audio at all.
- Free projects pause after a week without activity.
- Storing the audio would need Pro at $25/month, for about 100 MB of metadata.
- Its auth features aren't needed: there's one owner and one paired phone.

**Neon was the best standalone database.** It's free with no card, doesn't pause for inactivity, and this project would use a small part of its limits. That made it the fallback, not the first choice.

## Decision

**Run all three pieces in one Railway project:**
- the server container, which sleeps when idle and wakes on the next request
- Railway Postgres
- a Railway Bucket for the converted audio, which is S3-compatible, supports presigned links and doesn't charge for downloads

The phone streams straight from the bucket through presigned URLs, so audio never passes through the server.

**Plan for cost, as the owner chose it:**
1. Build and test on Railway's free trial, a one-time $5 credit for 30 days with no card needed.
2. When the trial ends, move to Railway's Free plan, which gave $1 of usage credit a month at the time ($5 since 2026-12-04).
3. If the Free credit isn't enough, move the database to Neon's free plan and keep the server and audio on Railway. Postgres running all the time is about half the estimated cost.

The fallback is Free + Neon, not Hobby, because the owner put $0 ahead of keeping everything in one place. Hobby, at $5/month, stays available if Free + Neon proves unreliable.

## Consequences

**The server stays portable so the fallback is cheap.**
- **Plain Postgres only.** The connection comes only from `DATABASE_URL`, and the schema comes from Alembic migrations. Moving to Neon is a `pg_dump`/`pg_restore` and one variable change; the steps are in `docs/light-audible.md` in `light-server`.
- **Standard S3 API for storage.** The endpoint is configurable, so Cloudflare R2, Tigris or MinIO work without code changes. `S3_ADDRESSING_STYLE` was added because Railway buckets use virtual-hosted URLs while MinIO uses path style.
- **No deadline any more:** Railway deletes trial volumes 30 days after a trial ends, but this workspace moved to the Free plan first.

**Conversion runs as a background job, and the phone polls for it.** Railway reportedly caps a single HTTP request at about 15 minutes. That limit comes from staff posts on Railway's forum, not official docs. Polling means the limit doesn't matter either way.

**Deploys come from GitHub, not the Railway CLI.** The owner wanted to create the project in the dashboard and deploy on push.
- Railway deploys `main` of `light-server`, with Root Directory `/`. Pushes to this repo no longer deploy anything. Until 2026-12-24 it deployed this repo's `/server` folder.
- Auto-deploy can be turned off by disconnecting the branch in **Settings → Source**.
- Railway's config-as-code (`railway.json`) is deprecated: new services can't opt in after 2026-08-28, and it stopped working on 2026-12-01. So the health check (`/api/health`) and restart policy are set in the dashboard, and the file was removed.

## Revisit when

- **The Free plan's credit runs out.** Services stop until the next billing period, which starts on the 10th. Check usage against the $5 and follow step 3 if it's over.
- **Railway changes its plans.** It has done so often. Check https://railway.com/pricing before relying on the figures above.
- **The library or listening grows well past the estimates.** Storage and streaming are the costs that scale.
