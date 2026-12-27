# MIRCA

**Different Mechanisms, Same Failure** · *Using Internal Signals to Help Coding Agents Recover*

[SWE-bench](docs/SWE.md) · [HybridGym-Issue](docs/HybridGym.md) · [Ablations](docs/REPRODUCTION.md) · [Case study](docs/sequence-source-ablation.md) · [中文方法说明](docs/METHODS.zh-CN.md)

A monitor tells a coding agent **where to retry**. MIRCA uses the model’s internal signals to suggest **what to check** at that step.

![MIRCA uses diagnostic feedback to guide a retry and distills verified repairs into experience cards for new tasks.](docs/figures/overview.svg)

## Abstract

Trajectory monitors can identify a decision that led a language model agent to fail. What should the agent do differently when it revisits that decision? The same observable error can have different causes and call for different corrections. We introduce Mechanism-Informed Recovery for Coding Agents (MIRCA), a framework that uses mechanistic interpretability (MI) to guide retries. A diagnostic agent learns from verified training repairs to interpret internal signals at the step flagged by a monitor and recommend a concrete check.

Across four models and two software repair benchmarks, adding this feedback improved resolution rates for both monitors under matched retry budgets. In a GPT-OSS-20B ablation on SWE-bench Lite, retrieving skills improved resolution with both monitors when probe readings were available. Without readings, resolution was unchanged for one monitor and fell for the other. On HybridGym-Issue, diagnostic feedback improved file localization in 11 of 12 model–monitor pairs.

## How MIRCA works

- **After a failure · Mechanistic Root-cause Rewind (MRR).** The monitor fixes one step and explains its choice. A diagnostic agent selects a [method card](docs/mi_doc_library/index.yaml), runs its probes and uses relevant skills learned from verified training repairs to recommend a check. The coding agent retries with this guidance.
- **Before a new task · Verified Experience Priming (VEP).** The agent receives a frozen set of experience cards once, before it acts. Each card describes when a past lesson applies, what to do and how to verify the change.

### A repair in practice

A scikit-learn assignment failed because the caller expected a one-dimensional array. Should the agent change the assignment or inspect the function that produced the array?

In the [case study](docs/sequence-source-ablation.md), three retries started at step 33. With no probe scores or with scores alone, the agent edited the caller. Both patches failed the original test. When the feedback paired the scores with an explicit check of the return shape, the agent found that `IsotonicRegression.predict()` returned `(3, 1)` under pandas output. It changed the function to return `(3,)`. The patch passed the failing test and all 45 regression tests.

## Results

### Software repair

| Stage | Comparison | Baseline | With MIRCA | Gain |
| --- | --- | ---: | ---: | ---: |
| First attempt | Base vs. VEP with the model’s own cards | 347/800 (43.4%) | **395/800 (49.4%)** | +6.0 pp |
| After recovery | Monitor alone vs. the same monitor with MRR | 837/1,600 (52.3%) | **896/1,600 (56.0%)** | +3.7 pp |

Each of four models tackles 150 SWE-bench Lite tasks and 50 Verified-mini tasks. Recovery totals include initial successes and count each model under two monitors. Gains are in percentage points (pp). Compare the two columns within each row.

**When do retrieved skills help?** On GPT-OSS-20B with SWE-bench Lite, adding skills to probe readings raised resolution by 4.0 pp with AgenTracer and 0.7 pp with the Judge. Without probes, adding skills left one rate unchanged and lowered the other.

![GPT-OSS-20B on 150 Lite tasks. The left panel varies the evidence available for diagnosis. The right panel varies the maximum number of retrieved skills.](docs/figures/ablation.svg)

**Whose experience transfers?** The model’s own cards improved first attempts in all eight model and benchmark combinations. On Lite, Qwen3.5-9B solved 44% of tasks with either library, but shared cards led to more gains and more regressions.

![First attempts with each model’s own cards and shared cards. Lost and gained show which fraction of tasks changed outcome relative to Base.](docs/figures/experience.svg)

### File localization

On [HybridGym-Issue](docs/HybridGym.md), MRR improved file localization in **11 of 12** model–monitor pairs across 750 test issues. With the Judge, GPT-OSS-20B improved from 373 to 508 successes and Qwen3.5-4B declined from 88 to 82. A successful localization requires a comment-only edit that touches at least one file in the reference patch.

## Getting started

### Run the local tests

From the repository root, use Python 3.12 and `uv`.

```bash
uv sync --locked --python 3.12.10 --extra dev
uv run --no-sync python -m pytest -q
```

For benchmark runs, supply the task files, model endpoints and any frozen libraries or failure traces required by the method. Keep credentials and run outputs outside version control. Use separate environments for SWE-bench and HybridGym-Issue.

### SWE-bench

Follow the [environment and model setup](docs/SWE.md#environment) on an isolated Linux worker. With the environment active and your task list in place, run the baseline.

```bash
python scripts/run_swe.py Base --dataset lite --config config.local.yaml \
  --tasks runtime/tasks.json --select runtime/test.txt --output-dir runtime/base
```

The [method guide](docs/SWE.md#running-the-methods) covers paired retries, training inputs, experience cards and scoring. The [AgenTracer-8B setup](docs/SWE.md#agentracer-inference) requires separate model access.

### HybridGym-Issue

Prepare the [HybridGym environment and inputs](docs/HybridGym.md#setup) before running the nine methods in Table 10.

```bash
python scripts/run_hybridgym.py --stage prepare
python scripts/run_hybridgym.py --model all --method all --stage plan
python scripts/run_hybridgym.py --model all --method all --stage run
python scripts/run_hybridgym.py --model all --method all --stage eval
```

### Ablations and case study

Use the [reproduction guide](docs/REPRODUCTION.md) for ablations, sensitivity analyses and timing. The [case study guide](docs/sequence-source-ablation.md) describes the inputs for Appendix D.

```bash
uv run --no-sync python scripts/run_study.py --help
uv run --no-sync python scripts/run_case_study.py --help
```

## Access and attribution

See the [research artifact license](LICENSE) and [third-party notices](docs/SWE.md#attribution-and-access) for usage terms.
