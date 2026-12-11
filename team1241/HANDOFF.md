# Team 1241 Parallax plan: handoff

This document is the brief for every thread that works on the team1241 fork of Parallax.
Read all of it before you start a step. Do one step for each thread. Do not start a
step before the check of the step before it passes.

## Goal

Run Parallax on a RunPod GPU pod, at `parallax.<domain>`, with:

- Clerk sign-in in front of all of it.
- The match splitter from APPS-Video-Scouting, so matches come from our clips, not
  only from TBA videos.
- The S3 bucket storage pattern from APPS-Video-Scouting, so a pod can be replaced
  without data loss.

## Decisions (do not change these without the user)

| Subject | Decision |
| --- | --- |
| Direction | Bring our splitter, storage and auth into Parallax. Do not port Parallax into APPS-Video-Scouting. |
| Hosting | One RunPod GPU pod runs all of Parallax (UI, API, SQLite, pipeline). Stop it when nobody uses it. |
| Auth | Clerk. Development instance first, production instance on the custom domain at step 4. |
| Public access | No Cloudflare. The domain DNS stays at its current provider. A Caddy service on Railway, on `parallax.<domain>`, proxies to the pod's RunPod proxy URL. Fallback: ngrok. |
| Storage | A new Railway bucket. Never the APPS-Video-Scouting production bucket. |
| Licence | AGPL-3.0. Keep `LICENSE` and copyright notices. The fork is public, and the code that runs on the pod must be pushed to it. |

## Rules for every thread

1. **Our code goes in `team1241/`** (a Python package at the repository root), plus
   `team1241/ui/` for frontend code. Change upstream files only with small hooks, such
   as one import or one `app.mount` line. Add each hook to `team1241/HOOKS.md` (file,
   line anchor, reason). This keeps `git merge upstream/main` easy.
2. **Git and GitHub.**
   - One person works on this repo. Commit on `main` and push straight to `origin main`.
     No branches and no PRs, unless the user asks for one.
   - No ticket IDs: this is a team1241 repo, not a CareQuilt repo.
   - The active `gh` account cannot see team1241 repos. Run gh as
     `GH_TOKEN=$(gh auth token --user juwels19) gh ...`.
   - If you ever open a PR: a PR from a fork targets Paradox2102's repo by default.
     Always pass `--repo team1241/parallax --base main`.
   - Commit or push only when the user asks (a step's stop point counts as asking).
3. **Remotes.** `origin` is `team1241/parallax`. `upstream` is
   `Paradox2102/frc-vision-scorer`. Merge `upstream/main` into our `main` in its own
   commit, with no other changes, and only when the user asks. Never push to
   `upstream`.
4. **Testing.** The Mac has no CUDA, and the full pipeline does not run on it. Test our
   code locally with pytest in a light Python 3.12 venv (`uv venv --python 3.12`), with
   only the packages our code needs. Merge, then try it on the pod with `rp push`. Do
   not rent a one-off pod to test before merge.
5. **Secrets.** Keys live only in `.env` (git-ignored) on the Mac and on the pod. Never
   commit them, print them or put them in a PR.
6. **Writing.** Canadian English. Short sentences. No em dashes.

## Reference: the parts of Parallax you will touch

Line numbers are for commit `15f5779`. Search for the anchor text if they moved.

| What | Where |
| --- | --- |
| FastAPI app | `web/app.py:1512` (`app = FastAPI(title="Parallax")`) |
| Existing middleware | `web/app.py:19139` (`class NoCacheMiddleware`) |
| Static mount (end of file) | `web/app.py:19149` (`app.mount("/static", ...)`) |
| Job submit | `web/app.py:18374` (`@app.post("/api/infer")`). Takes `video_file` or `youtube_url`, and `match_key` (a TBA key such as `2026cur_qm12`). It downloads YouTube videos inside the request. |
| Job start | A job starts when a client opens `/ws/infer/{job_id}`, not at submit. See `deploy/runpod/pod_job.py` for a headless client. |
| Job queue | `web/app.py:1521` (`MAX_CONCURRENT_JOBS`, default 1, and the `_job_slots` semaphore). `_run_job_serialized` holds a job until a slot is free and sends `queued` status messages. If the websocket closes while the job waits, the job is abandoned. |
| Staggered jobs | README section "Overlapping matches on one GPU". Needs `SAM_PHASE_LOCK_FILE` or `MAX_CONCURRENT_JOBS` > 1, and a bumper reader that stays loaded during tracking. |
| Local match videos | `web/field/auto_calibrate.py:203` (`local_video_for`). Looks in `data/test_footage/` and `data/videos/` for `<match_key>.mp4`. |
| Pod ports | `deploy/runpod/runpod_cli.py:487` (`"ports": ["22/tcp"]`) |
| Websocket URL | `web/static/app.js:1562`. Already uses `wss:` on HTTPS. |
| Pod bootstrap | `deploy/runpod/bootstrap.sh` (packages, venv, model downloads, starts the app on port 8004) |
| Storage on disk | `frc_scorer.db` (SQLite), `web/replays/`, `web/uploads/`, `data/videos/`, `data/test_footage/`, `data/event_anchors/`, `data/match13_cache/`, `data/fuel_attribution/`, `data/floor_fuel/`, `data/robot_height/` |
| Python pins | `deploy/runpod/requirements-runpod.txt` (`numpy==2.3.5`, `opencv-python-headless==5.1.0.95`) |

## Reference: the parts of APPS-Video-Scouting you will copy

Repository: `~/Documents/robots/APPS-Video-Scouting` (`team1241/APPS-Video-Scouting`).

| What | Where |
| --- | --- |
| Splitter app | `apps/splitter/splitter/` (`server.py` has `create_app()`, `worker.py`, `jobs.py`, `fast.py`) |
| Splitter helpers | `src/scouting/vod_split.py`, `vod_media.py`, `bucket.py`, `clip_moves.py`, and `scripts/text_ocr.py` |
| Splitter pins | `apps/splitter/requirements.lock` (installed with `--no-deps`), on top of `backend/requirements.lock` |
| Splitter image | `apps/splitter/Dockerfile` (deno, ffmpeg, RapidOCR model download) |
| Splitter UI | `frontend/src/pages/Splitter.tsx`, `frontend/src/components/SplitEditor.tsx`, `frontend/src/lib/splitter.ts` |
| Splitter docs | `docs/splitter-app.md` |
| Bucket sync | `src/scouting/bucket.py`, `scripts/sync_bucket.py`, and "Existing bucket synchronization" in `docs/railway.md` |
| Caddy proxy pattern | `frontend/Caddyfile` |

**Splitter match keys to TBA keys.** The splitter names matches with
`vod_split.match_key()`. Change them as follows, with the job's TBA event key:

| Splitter key | Parallax `match_key` |
| --- | --- |
| `q12` | `<event>_qm12` |
| `playoff5` | `<event>_sf5m1` |
| `final2` | `<event>_f1m2` |
| `practice…`, `tiebreaker…`, `unnamed-…`, a repeated name (`q12-2`), `…-replay` | skip |

## Known limits of the public route

The RunPod proxy runs on Cloudflare. Through it:

- A request that takes longer than about 100 s fails. Stock `/api/infer` with a YouTube
  link can take longer, so until step 7 start those jobs over `rp tunnel`.
- A request body larger than 100 MB fails. A full match uploaded on Parallax's main page
  is about 120 MB. The splitter uploads in 32 MB pieces, so it works.
- A websocket that stays quiet for a long time can close. The job keeps running, and the
  page can reconnect to it.

If these cause real problems, change step 4 to ngrok. No other step changes.

## Steps

### Step 0: accounts and local set-up

Owner: the user, with help from an agent.

Status: **done** on 2026-12-10.

- [x] Local checkout at `~/Documents/robots/parallax` (T3 project `parallax`).
- [x] `git-lfs` and `uv` installed. LFS weights pulled (13 files, 596 MB).
- [x] `upstream` remote added.
- [x] `.env` created from `.env.example`.
- [x] `TBA_API_KEY`, `HF_TOKEN`, `JEV_TYPESAFE_API_TOKEN` and `RUNPOD_API` are in
      `.env`. An agent checked that each has a value. It did not check that the keys
      work, or that `HF_TOKEN` has `facebook/sam3` access. Step 1 shows this.
- [x] Clerk application created (reported by the user, not checked by an agent).
- [x] Railway bucket created (reported by the user, not checked by an agent).
- [x] CNAME access at the DNS provider (reported by the user, not checked by an agent).
- [x] `main` fast-forwarded to `upstream/main` (`15f5779`, 17 commits) and pushed to
      `origin`. Our `main` and `upstream/main` are now the same.

What the upstream sync changed for this plan:

- The job queue (`MAX_CONCURRENT_JOBS`) was already in Parallax. The sync adds
  **staggered jobs**: the next match runs SAM 3 tracking while the match before it is
  in analysis. See the "Job queue" and "Staggered jobs" rows in the reference table.
- Staggering needs a bumper reader that stays loaded during tracking. The local Gemma
  judge on a 24 GB card is stopped for tracking, so it does not work with staggering.
  Use hosted Jev, or set `JUDGE_PHASE_EXCLUSIVE=0` on a GPU with spare VRAM.
- Upstream's README says one match per cheap server scales almost linearly, and that an
  RTX 5090 runs a match in about 5 minutes. `rp` now also supports vast.ai
  (`--provider vast`). Our hosting decision stays RunPod.
- No changes to `deploy/runpod/`. The line anchors in the reference table are updated.

Check results on 2026-12-10: `git lfs ls-files` shows 13 files, all downloaded. `.env`
has the 4 keys. `python3 deploy/runpod/runpod_cli.py --help` runs.

### Step 1: stock Parallax on a pod

Owner: the user (renting a pod costs money). An agent can help with commands.

1. `alias rp='python3 deploy/runpod/runpod_cli.py'`
2. `yolo26n.pt` (the Ultralytics person detector) must be at the repository root. It is
   git-ignored. Download it from
   `https://github.com/ultralytics/assets/releases/download/v8.4.0/yolo26n.pt`.
   (Done on the Mac on 2026-12-10.)
3. `rp gpus`, then `rp up --dry-run --secrets-from-env --no-judge --no-vllm`, then
   `rp up --gpu "<type>" --yes --secrets-from-env --no-judge --no-vllm`. `rp up` asks for 8 or
   more vCPUs by default. The pipeline uses about 3 to 4 cores, and CPU clock speed
   matters.
4. Bumper reader: the local Gemma judge needs `data/teacher/models/frc_judge_e4b_v3.tar`,
   which is not in the repo or LFS. `--no-judge` (a team1241 hook, see `HOOKS.md`)
   skips it, and the bumper reader uses hosted Jev. To use the local judge later, get
   the file from Paradox and leave out `--no-judge`.
5. `rp tunnel --reconnect`, then open `http://localhost:8014`.
6. Load a past event, confirm its calibration on `/calibrate`, and run one match from
   its TBA video.
7. Optional: run two matches with `MAX_CONCURRENT_JOBS=2` and hosted Jev, to see if
   staggering helps on this GPU. Record the result, but keep the baseline at one job.

Check: the replay and `/scouting` show results. Write the GPU type, the vCPU count and
the time for the match in `team1241/DEPLOY.md`. This is the baseline.

### Step 2: a pod you can rebuild

Owner: the user. An agent writes `team1241/DEPLOY.md`.

1. `rp stop`, then start the pod again. The container disk is wiped, and the bootstrap
   runs again.
2. `rp pull`, then `rp terminate`.
3. Create a new pod with only the commands in `team1241/DEPLOY.md`.

Check: the new pod gives the same result as step 1.

### Step 3: Clerk sign-in

Owner: an agent. Stop point: commit and push to `main`.

1. Add `team1241/auth.py`: a **pure ASGI** middleware. Starlette's
   `BaseHTTPMiddleware` does not run for websockets, and `/ws/infer/*` must be covered.
2. For each HTTP request and websocket handshake, read the `__session` cookie and
   verify it as a Clerk session JWT against the instance's JWKS (cache the keys).
   Check `exp`, `nbf` and `azp` (the allowed origins).
3. Without a valid session:
   - `/api/*`, `/ws/*`, `/docs`, `/openapi.json` and media: return 401 (close the
     websocket with code 4401).
   - Pages (`/`, `/calibrate`, `/scouting`, later `/splitter`): send the browser to
     a sign-in page served by `team1241/`.
4. Leave `/healthz` open. Add it if Parallax has none.
5. Add ClerkJS to the sign-in page and to each Parallax HTML page, so the session cookie
   stays fresh. Do not change Parallax's `fetch` calls: they are same-origin, so the
   cookie goes with them.
6. Configuration in `.env`: `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` (or
   `CLERK_JWT_KEY` for verification without network calls), `CLERK_AUTHORIZED_PARTIES`.
   With no Clerk configuration, the app must refuse to start on a public port, not
   start without sign-in.
7. Limit sign-in to the team with Clerk's allowlist or restricted mode (the user sets
   this in the Clerk dashboard).
8. Tests: pytest with a small FastAPI test app that uses the middleware: valid, expired
   and missing session, wrong `azp`, websocket accepted and refused, `/healthz` open.

Check, after merge, on the pod over `rp tunnel` with the development instance: `curl`
without a session gets 401 on the API and on the websocket. A signed-in browser can run
a match, see live progress and seek in a replay video.

### Step 4: the public domain

Owner: an agent for the code. The user creates the Railway service, the DNS records and
the Clerk production instance. Stop point: commit and push to `main`.

1. In `deploy/runpod/runpod_cli.py`, add an `--http-port` option to `up` that adds
   `<port>/http` to `"ports"`. Use it only after step 3 is merged and on the pod.
2. Add `team1241/proxy/Caddyfile` for a Railway Caddy service. It forwards everything
   to `PARALLAX_UPSTREAM` (`https://<pod-id>-8004.proxy.runpod.net`), sets `Host` to
   the upstream host, and keeps websockets, cookies and `Range` headers. Follow the
   pattern of `frontend/Caddyfile` in APPS-Video-Scouting.
3. Document in `team1241/DEPLOY.md`:
   - the Railway service settings and the `parallax.<domain>` custom domain (one CNAME
     at the DNS provider);
   - the Clerk production instance and its DNS records at the DNS provider;
   - "after a new pod: update `PARALLAX_UPSTREAM` on Railway".

Check: on a phone that is not on your network, sign in, follow a match's progress, and
seek in a replay video. After you sign out, the API returns 401.

### Step 5: bucket storage

Owner: an agent. Stop point: commit and push to `main`.

1. Port `bucket.py` and `sync_bucket.py` into `team1241/storage/`. Keep the credential
   names: `BUCKET`, `ENDPOINT`, `REGION`, `ACCESS_KEY_ID`, `SECRET_ACCESS_KEY`.
2. Sync the paths in the storage row of the Parallax reference table above. For the
   database, upload a snapshot made with `sqlite3 frc_scorer.db ".backup ..."`, never
   the live file. Do not sync `data/teacher/`, `runs/`, `.venv` or model caches.
3. Pull missing files when the pod starts (hook into `bootstrap.sh` before the app
   starts). Push every 15 minutes, and once more in `web/stop.sh`.
4. Tests: a local run against a test bucket or a stub (plan, push, pull, snapshot).

Check: terminate the pod, create a new one, and all events and replays come back.

### Step 6: splitter backend

Owner: an agent. Stop point: commit and push to `main`.

1. Copy the splitter app and helpers into `team1241/splitter/`. Change the
   `from scouting ...` imports.
2. Add the splitter pins to the pod requirements, installed with `--no-deps` as in
   APPS-Video-Scouting. Check them against Parallax's `numpy==2.3.5` and
   `opencv-python-headless==5.1.0.95`.
3. Download the RapidOCR models in `bootstrap.sh` (`text_ocr.engine()`).
4. Mount it: `app.mount("/splitter", create_app())`. Routes become `/splitter/api/...`.
   Leave `SPLITTER_PASSWORD` unset: the Clerk middleware covers the mount.
5. Pod settings: `SPLITTER_DATA` on `/workspace`, `SPLITTER_MAX_JOBS=1`,
   `SPLITTER_OCR_WORKERS=2`, and `YTDLP_COOKIES` (YouTube blocks datacentre IPs).
6. Tests: the splitter's own tests from APPS-Video-Scouting, run locally.

Check: on the pod, a splitter job on an uploaded recording and a job on a YouTube link
both cut clips, and the clips are in the bucket.

### Step 7: from clip to Parallax job

Owner: an agent. Stop point: commit and push to `main`.

1. Add a poller thread in `team1241/` that reads the splitter's job files and
   hard-links each cut clip to `data/videos/<tba_match_key>.mp4` (see the key table).
2. In `/api/infer`, use `local_video_for(match_key)` when it finds a file, before
   `youtube_url`. This also removes the 100 s problem for jobs.
3. Use the upstream job queue for queued matches. Do not build a second queue. A job
   starts only when a client opens `/ws/infer/{job_id}`, and a queued job is abandoned
   when its websocket closes. So the poller must either hold a websocket open for each
   job until it ends (as `deploy/runpod/pod_job.py` does), or add a small server-side
   start hook. Choose one, and tell the user before you change upstream files.
4. Tests: key mapping, linking, and `/api/infer` choosing the local file.

Check: a match from a clip runs with the normal **Run** button, for a match whose TBA
video you did not use.

### Step 8: splitter page

Owner: an agent. Stop point: commit and push to `main`.

1. Build the splitter page from APPS-Video-Scouting as its own Vite bundle in
   `team1241/ui/`, without `AppShell` or the router. Use `@clerk/clerk-react`.
2. Serve it from the splitter app (the mount takes every `/splitter` path), with the
   built files in the repository or built in `bootstrap.sh`.
3. Add a "Splitter" link next to the `/scouting` link in `web/static/index.html`,
   `calibrate.html` and `scouting.html`.

Check: in the browser, the whole flow works: link, clips, run, replay.

### Step 9: live rehearsal

Owner: the user.

Use a past event's stream, or `rp swarm live --rehearse`, with the splitter in place of
TBA videos.

Check: processing keeps up with a live event.

## Brief for a new thread

Paste this, with the step number, to start a thread in the `parallax` project:

> Read `team1241/HANDOFF.md` in full. Do step N only, and follow its rules. Stop at the
> step's stop point and give me the check results. If a decision in the handoff seems
> wrong, tell me before you change it.
