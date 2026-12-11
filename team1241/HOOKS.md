# Upstream hooks

Every change that team1241 makes to a file that came from upstream
(`Paradox2102/frc-vision-scorer`). Check this list when a merge of `upstream/main`
conflicts, and when upstream adds a feature that makes one of these changes unneeded.

| File | Anchor | Change | Reason |
| --- | --- | --- | --- |
| `deploy/runpod/runpod_cli.py` | `class WeightSpec`, `def weights_manifest`, `def plan_bundle`, `def deploy_to_pod`, `def judge_boot_args`, `def cmd_push`, the `up` parser | `rp up --no-judge`: skips `frc_judge_e4b_v3.tar` in the weights check and passes `--no-judge` to `bootstrap.sh`. The pod state keeps the choice for `rp push --bootstrap` and `rp push --with-weights`. | The local FRC Judge adapter is not in the repo or LFS. Without it, `rp up` refused to start. With `--no-judge`, the bumper reader uses hosted Jev (`JEV_TYPESAFE_API_TOKEN`). |

New files next to upstream files (no conflict risk, listed so they are easy to find):

| File | Reason |
| --- | --- |
| `tests/test_runpod_no_judge.py` | Tests for `rp up --no-judge`. |
