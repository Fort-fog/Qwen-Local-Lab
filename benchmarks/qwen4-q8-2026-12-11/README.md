# Qwen4-35B-A3B-Q8 — local EvalPlus benchmark

**Run date:** 2026-12-11  
**Model endpoint ID:** `qwen4-35b-a3b-q8`  
**Hardware:** one AMD Radeon RX 7800 XT (16 GB VRAM) used for inference.

## Results (pass@1)

| Dataset | Tasks | Base passed | Base pass@1 | Plus passed | Plus pass@1 |
|---|---:|---:|---:|---:|---:|
| HumanEval / HumanEval+ | 164 | 160 | **97.56%** | 147 | **89.63%** |
| MBPP / MBPP+ | 378 | 357 | **94.44%** | 271 | **71.69%** |
| Combined (task-weighted, unofficial) | 542 | 517 | 95.39% | 418 | 77.12% |

One generated solution per task. Plus includes the original tests and additional tests. The combined rows are descriptive aggregates, not official separate EvalPlus benchmark scores. Base and Plus are not independent task sets.

## Environment and generation protocol

Operator-reported configuration:

- AMD Ryzen 7 5700X, 64 GB RAM; AMD Radeon RX 7800 XT 16 GB.
- Ubuntu 24.04; Strata engine 0.1.74 HIP.
- Model: Qwen4-35B-A3B Q8, 131072-token context, Thinking HIGH.
- Original [EvalPlus](https://github.com/evalplus/evalplus) runner, commit `26d6d00bb1fd0fa37f39c99d5290da67891d1c5e`.
- HumanEvalPlus v0.1.10 (164 tasks); MbppPlus v0.2.0 (378 tasks).
- OpenAIChatDecoder against a local OpenAI-compatible endpoint, greedy decoding, temperature 0, batch size 1, one sample per task, maximum new tokens 16384.
- Instruction prefix: `Please provide a self-contained Python script that solves the following problem in a markdown code block:`
- Independent requests, without a coding-agent harness, manual solution repairs or iterative feedback from the evaluator.
- Standard EvalPlus sanitization; raw and sanitized solutions saved separately.
- First five HumanEval samples were generated in an initial diagnostic run and retained when the full run resumed; the remaining 159 and all 378 MBPP tasks were then generated.
- Evaluation used separate systemd-isolated runs with the original evaluator. Network access was disabled in the evaluation sandbox according to the operator's run procedure.

The terminal transcript confirms the endpoint ID, 131072 context, matching local dataset checksums, completed sample counts, evaluator exit status 0 for both sets, and the final scores. Engine and generation settings above are operator-reported, not independently reconstructed from model weights or server logs.

## Timing

| Stage | Seconds | Wall time |
|---|---:|---:|
| HumanEval resumed generation (159 new samples) | 3282.34 | 54m 42s |
| MBPP generation (378 samples) | 10804.64 | 3h 00m 05s |
| Main generation total (537 new samples) | 14086.98 | 3h 54m 47s |
| HumanEval evaluation service | 32.056 | 32s |
| MBPP evaluation service | 56.233 | 56s |

The initial five-sample diagnostic run is excluded from main generation timing. Evaluation service times total 88.289 seconds, excluding time outside the services.

## Observations

- 4 HumanEval and 21 MBPP solutions failed the base tests.
- 13 additional HumanEval and 86 additional MBPP solutions failed the extended checks after passing base.
- 124 of the 542 solutions did not pass the Plus criteria.
- Python invalid-escape SyntaxWarnings occurred during generation/evaluation but did not interrupt the completed run.
- Both evaluation services exited successfully; this means the evaluator finished, not that all generated solutions passed.

## Evidence and limitations

- [Redacted console evidence](console-evidence.md) contains the actual terminal evaluation output and numerical results.
- Per-task `samples.jsonl`, `samples.raw.jsonl` and `final-report.json` for both datasets were saved on the operator's machine; they were not supplied for this publication and are not yet included.
- This is a single local run, not an independently reproduced result or a claim of leaderboard equivalence. No inference weights, private paths, credentials, or full private conversation are published.
- Exact per-task failure causes and weight hashes have not been audited for this report.

## Summary

On this local configuration, Qwen4-35B-A3B-Q8 achieved **97.56% HumanEval**, **89.63% HumanEval+**, **94.44% MBPP**, and **71.69% MBPP+** pass@1, across 542 tasks.
