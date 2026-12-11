# Upstream hooks

Every change that team1241 makes to a file that came from upstream
(`Paradox2102/frc-vision-scorer`). Check this list when a merge of `upstream/main`
conflicts, and when upstream adds a feature that makes one of these changes unneeded.

| File | Anchor | Change | Reason |
| --- | --- | --- | --- |
| `deploy/runpod/runpod_cli.py` | `class WeightSpec`, `def weights_manifest`, `def plan_bundle`, `def deploy_to_pod`, `def pod_boot_args`, `def cmd_push`, the `up` parser | `rp up --no-judge`: skips `frc_judge_e4b_v3.tar` in the weights check and passes `--no-judge` to `bootstrap.sh`. The pod state keeps the choice for `rp push --bootstrap` and `rp push --with-weights`. | The local FRC Judge adapter is not in the repo or LFS. Without it, `rp up` refused to start. With `--no-judge`, the bumper reader uses hosted Jev (`JEV_TYPESAFE_API_TOKEN`). |
| `deploy/runpod/runpod_cli.py` | `REST =`, `class RunPodHTTPError`, `def pod_view`, `def get_pod`, `def api_body`, `def create_pod`, `def pod_action`, `def build_create_body`, `cmd_up` (start, create), `cmd_stop` | RunPod REST v1 to v2: base URL `https://api.runpod.io/v2`, the v2 create body, one GPU type per create (`create_pod` tries each type in `_gpus`), start and stop through `/pods/{id}/action`, and `pod_view` maps v2 pods onto the v1 field names the rest of the CLI reads. | RunPod retired REST v1 (`rest.runpod.io`) on 2026-11-15. `rp up` failed with a URL error. Upstream still uses v1 on 2026-12-10. Remove this hook if upstream moves to v2. |
| `deploy/runpod/swarm.py` | `def create_pods`, `cmd_stop` | Uses `cli.create_pod` and `cli.pod_action`, and reads `_gpus` and `image` from the v2 body. | Same v2 move. |
| `tests/test_runpod_deploy.py`, `tests/test_runpod_swarm.py` | `test_requirements_pins` (yt-dlp pin), `test_create_body_dry_run_shape`, `test_partial_pod_creation_keeps_created_pods`, `test_swarm_up_dry_run_creates_nothing`, `test_lost_members_are_stopped_pulled_billed_and_revived` | Expect v2 body fields and the `/action` path. | Same v2 move. |
| `deploy/runpod/bootstrap.sh` | `has no kernels for` (import smoke test) | The GPU check accepts kernels built for an older minor version of the same major architecture (for example `sm_86` on an `sm_89` L40S). | The check refused every Ada GPU (L40S, RTX 4090, RTX 6000 Ada), because PyTorch's cu128 wheels list `sm_86` but not `sm_89`. CUDA runs `sm_86` code on `sm_89`, and the matmul after the check proves it. |
| `deploy/runpod/runpod_cli.py` | `def pod_boot_args`, the `up` parser | `rp up --no-vllm` skips the optional vLLM reader install (only `tune` arm Q uses it). The pod state keeps the choice, like `--no-judge`. | Saves about 7 minutes on a first install. |
| `.gitignore` | end of file | Ignores `team1241/secrets/`. | Local secrets, such as the YouTube cookies file, live there. |
| `.env.example` | `YTDLP_COOKIES_FILE` | The example path is `team1241/secrets/youtube_cookies.txt`. | Points at the ignored secrets folder. |
| `deploy/runpod/requirements-runpod.txt` | `yt-dlp==` | `yt-dlp==2026.12.6` and new `yt-dlp-ejs==0.9.0`. | yt-dlp 2026.10.26 had no working JS challenge solver for YouTube's current player, so YouTube offered only images ("Requested format is not available"). `yt-dlp-ejs` is the solver; it runs on deno. Drop this hook when upstream pins a newer yt-dlp with `yt-dlp-ejs`. |

New files next to upstream files (no conflict risk, listed so they are easy to find):

| File | Reason |
| --- | --- |
| `tests/test_runpod_no_judge.py` | Tests for `rp up --no-judge`. |
| `tests/test_runpod_rest_v2.py` | Tests for the RunPod REST v2 client. |
