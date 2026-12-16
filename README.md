diff --git a/README.md b/README.md
index f05ed2f..4eb37e6 100644
--- a/README.md
+++ b/README.md
@@ -183,7 +183,10 @@ Numbers from `results/` (mean ± sd over three seeds; `b0replay` is a determinis
 - **G2** is partial: the detectors disagree on some smells (kappa 0.02 on ExceptionHandling), but targeting only consensus smells lowers accepted-and-safe by 15 points (40.9 vs 25.8 %, 450 pairs, p < 0.001).
 - **G6** is partial: with matched targets (`-G2`) the adaptive system beats `b1` by 5.1 points (p = 0.02), but the full system is below the fixed-retry baseline `b1` (25.8 vs 35.8 %, 450 pairs, p < 0.001) and level with its own fixed policy (26.2 %, p = 0.85). The in-system ablation shows the policy alone is not the cause.
 
-Rebuild every table and figure from the run folders (unpack `hasan_runs.tgz` and `hasan_e1.tgz` into the repository root, so they land in `runs/`; no LLM calls):
+Rebuild every table and figure from the committed run folders (no LLM calls, no Java, a few minutes): `make reproduce`.
+It unpacks each `logs/<run>/` (config, report, state, `trajectories.tar.gz`) into `runs/`, then runs `RUN=0 bash experiments/run_all.sh`,
+which does the steps below and copies the tables and figures into `paper/tables/` and `paper/figures/`. Only the figure PDFs differ
+byte-wise from the committed ones (embedded timestamps); every `.tex` table and the gap table above come out identical.
 
 ```bash
 X="python3 -m testdebt.team.gulsher.experiments"
@@ -191,10 +194,50 @@ for e in E1 E2 E3 E5 ES E4 E6; do $X summarize $e; done
 python3 -m testdebt.team.hasan.failures runs/E3_s3_s1 runs/E3_s3_s2 runs/E3_s3_s3 --name E3
 python3 -m testdebt.team.hasan.figures
 python3 -m testdebt.team.hasan.gap_table --readme README.md
-python3 -m testdebt.eval.coverage logs/E3_s3_s1   # JaCoCo post-hoc check -> results/coverage/ (jars: see src/testdebt/tools/jacoco.py)
+python3 -m testdebt.eval.coverage logs/E3_s3_s1   # JaCoCo post-hoc check -> results/coverage/ (needs Java and the JaCoCo jars: see src/testdebt/tools/jacoco.py)
 python3 scripts/paired_extra.py
 ```
-Then copy the tables and figures into `paper/` as the last lines of `experiments/run_all.sh` do.
+
+## Reproducing the paper
+
+**Frozen commits.** Every reported run was made with `--frozen` from a clean tree, and its `logs/<run>/config.json` records the commit
+(`git_commit`, `git_dirty: false`):
+
+| Runs | Commit | Tag |
+|---|---|---|
+| all seed-1 runs (E1, E2, E3, E5, ES), plus E3 seeds 2-3 and E5 `s3-G1` seeds 2-3 | `3b992f2` | `frozen-seed1` |
+| seeds 2-3 of E2, E5 (`minus_all`, `s3-G2`, `s3-G6`, `s3-memory`) and ES | `e9ff1c8` | `frozen-seeds23` |
+
+(`grep git_commit logs/*/config.json` lists the commit of every run.) `main` was rewritten after the runs, so these hashes are not in `main`'s history:
+`3b992f2` is `32d0f8f` on `main` and `e9ff1c8` is `2c9988d` (identical trees, `git diff 3b992f2 32d0f8f` is empty). The original commits stay
+reachable through the tags and the branches `hasan/phase2-results` and `hasan/seeds-2-3`; `git fetch --tags origin` fetches them.
+
+**Trajectories.** `logs/<run>/trajectories.tar.gz` holds one JSON event per agent step for all 43 reported runs: 150 tests for each
+test-split run, 484 for the E1 replay, 20 for the ES sensitivity runs (dev split). See `logs/README.md` for how to read one.
+
+**Which script makes which paper table.** All of them are written by `experiments/run_all.sh`; none is typed by hand.
+
+| Paper table | File in `paper/tables/` | Produced by |
+|---|---|---|
+| Systems, E1-E3 (`tab:systems`) | `E3.tex`, `E2.tex` | `experiments ... summarize E3`, `summarize E2` |
+| Rule-i reduction vs the base paper (`tab:vspaper`) | `E2_vs_paper.tex` | `summarize E2` |
+| Gap resolution (`tab:gaps`, also in this README) | `gap_table.tex` | `team/hasan/gap_table.py` |
+| Ablation, E5 (`tab:ablation`) | `E5_delta.tex` | `summarize E5` (needs E3) |
+| Retry-cap sensitivity, ES (`tab:sensitivity`) | `ES.tex` | `summarize ES` |
+| Efficiency and reliability, E6 (`tab:e6`) | `E6.tex` | `summarize E6` |
+| Failure modes (`tab:failures`) | `failures.tex` | `team/hasan/failures.py` |
+| Figures | `paper/figures/fig_*.pdf` | `team/hasan/figures.py` |
+
+E1 (`results/E1/`) appears in the paper only as the `b0replay` row of the E6 table; E4 (detector agreement between tsDetect and JNose on all 484 tests, `results/E4/`) is quoted in the text, not in a table.
+The paired tests (450 test-seed pairs) come from `scripts/paired_extra.py` and `summarize`; they are quoted in the text.
+
+**What each path needs.**
+
+| Goal | Needs |
+|---|---|
+| Rebuild all tables and figures (`make reproduce`) | Python 3 with `requirements.txt`; nothing else |
+| Re-run the LLM experiments (`make all`) | `make setup` first: JDK 17 and Maven, `data/projects/` (cloned and pinned by `scripts/setup_projects.sh`), `data/eval_*.jsonl` (built there), the JNose jars (`get_jnose.sh`), a Cerebras key in `.env`. These are gitignored on purpose. LLM output varies between runs, so a re-run will not match the logged numbers exactly; the logged runs are the evidence. |
+| JaCoCo coverage check | Java and the JaCoCo jars (`src/testdebt/tools/jacoco.py`) |
 
 ## Phase 1 feedback addressed
 
