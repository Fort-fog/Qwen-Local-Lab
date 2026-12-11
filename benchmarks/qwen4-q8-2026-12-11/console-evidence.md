# Evaluation console evidence

Excerpt of the operator-supplied terminal transcript, 2026-12-11. Authentication prompt and ephemeral service identifiers redacted; numerical results unchanged. The original per-task JSON reports are not included in this publication.

```text
OpenAIChatDecoder •100% ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 378/378 • 3:00:04
GENERATION COMPLETE: mbpp
SAMPLES: 378
ELAPSED: 10804.64

TOTAL SOLUTIONS: 542
===== GENERATION FINISHED =====
===== START INDEPENDENT EVALUATION =====
[sudo] authentication prompt omitted
===== EVALUATE humaneval =====
true
true
Running as unit: evalplus-humaneval-[run-id].service
Computing expected output...
Expected outputs computed in 11.12s
Reading samples...
164it [00:00, 2498.34it/s]
100%|██████████| 164/164 [00:09<00:00, 16.73it/s]
humaneval (base tests)
pass@1:	0.976
humaneval+ (base + extra tests)
pass@1:	0.896
Finished with result: success
Main processes terminated with: code=exited/status=0
Service runtime: 32.056s
CPU time consumed: 41.074s
Memory peak: 256.0K
Memory swap peak: 0B
true
===== humaneval RESULTS =====
{
  "total": 164,
  "base_pass": 160,
  "plus_pass": 147,
  "pass_at_k": {
    "base": {
      "pass@1": 0.975609756097561
    },
    "plus": {
      "pass@1": 0.8963414634146342
    }
  }
}
===== EVALUATE mbpp =====
true
true
Running as unit: evalplus-mbpp-[run-id].service
Computing expected output...
<string>:9: SyntaxWarning: invalid escape sequence '\w'
<string>:9: SyntaxWarning: invalid escape sequence '\w'
<string>:8: SyntaxWarning: invalid escape sequence '\.'
<string>:8: SyntaxWarning: invalid escape sequence '\.'
Expected outputs computed in 33.21s
Reading samples...
378it [00:00, 2758.96it/s]
100%|██████████| 378/378 [00:18<00:00, 19.99it/s]
mbpp (base tests)
pass@1:	0.944
mbpp+ (base + extra tests)
pass@1:	0.717
Finished with result: success
Main processes terminated with: code=exited/status=0
Service runtime: 56.233s
CPU time consumed: 1min 41.805s
Memory peak: 256.0K
Memory swap peak: 0B
true
===== mbpp RESULTS =====
{
  "total": 378,
  "base_pass": 357,
  "plus_pass": 271,
  "pass_at_k": {
    "base": {
      "pass@1": 0.9444444444444444
    },
    "plus": {
      "pass@1": 0.716931216931217
    }
  }
}
===== FINAL BENCHMARK SUMMARY =====
--- humaneval ---
{
  "base": {
    "pass@1": 0.975609756097561
  },
  "plus": {
    "pass@1": 0.8963414634146342
  }
}
--- mbpp ---
{
  "base": {
    "pass@1": 0.9444444444444444
  },
  "plus": {
    "pass@1": 0.716931216931217
  }
}
```
