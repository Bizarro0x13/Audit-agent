# Evaluation results

Targets: Ethernaut @ `d05643a40a` plus our own safe controls. 13 target group(s), 31 labeled bugs in this run. 3 repeat(s); mean ± std over repeats that fully completed. Models: analyst `claude-haiku-5-5`, verifier `claude-haiku-5-5`.

Caveats: ground truth is a short list of deliberate bugs, so a finding that hits none of them may still be real and precision is a lower bound. Safe controls are original code reviewed once (see eval/safe/REVIEW.md); a finding on one counts as a false positive. Ethernaut is public and may be in model training data. Cost uses published per-model prices (models.py); token counts are exact. Treat differences inside the spread as noise.

| variant | group | recall | precision | FP file rate | findings | cost | tokens in/out | seconds | repeats used | failed runs |
|---|---|---|---|---|---|---|---|---|---|---|
| single | train | 74% ±9% | 97% ±5% | - | 10.3 | $0.004 | 8143/6612 | 37 | 3/3 | 0 |
| single | heldout | 87% ±6% | 84% ±5% | - | 10.3 | $0.005 | 10154/8952 | 44 | 3/3 | 0 |
| single | unseen | 67% ±7% | 100% ±0% | - | 5.3 | $0.003 | 5554/4340 | 22 | 3/3 | 0 |
| single | safe-heldout | - | - | 0% ±0% | 0.0 | $0.001 | 3941/1319 | 7 | 3/3 | 0 |
| single | safe-train | - | - | 0% ±0% | 0.0 | $0.001 | 7363/1415 | 8 | 3/3 | 0 |
| graph_noverify | train | 87% ±9% | 74% ±5% | - | 17.0 | $0.021 | 44352/32560 | 186 | 3/3 | 0 |
| graph_noverify | heldout | 100% ±0% | 79% ±2% | - | 16.0 | $0.026 | 49144/41796 | 224 | 3/3 | 0 |
| graph_noverify | unseen | 96% ±7% | 93% ±6% | - | 9.0 | $0.012 | 27203/19495 | 112 | 3/3 | 0 |
| graph_noverify | safe-heldout | - | - | 17% ±14% | 0.7 | $0.006 | 20850/8501 | 55 | 3/3 | 0 |
| graph_noverify | safe-train | - | - | 4% ±7% | 0.3 | $0.008 | 30306/10089 | 71 | 3/3 | 0 |
| graph_verify | train | 92% ±0% | 79% ±4% | - | 17.3 | $0.032 | 74610/48925 | 279 | 3/3 | 0 |
| graph_verify | heldout | 93% ±6% | 76% ±1% | - | 14.0 | $0.035 | 76878/54999 | 297 | 3/3 | 0 |
| graph_verify | unseen | 96% ±7% | 88% ±1% | - | 8.7 | $0.018 | 41143/26787 | 153 | 3/3 | 0 |
| graph_verify | safe-heldout | - | - | 0% ±0% | 0.0 | $0.007 | 21953/8758 | 56 | 3/3 | 0 |
| graph_verify | safe-train | - | - | 8% ±14% | 0.7 | $0.009 | 31372/11338 | 77 | 3/3 | 0 |

## Recall by difficulty (all vulnerable targets in this run)

| variant | easy | medium | hard |
|---|---|---|---|
| single | 73% ±15% | 79% ±10% | 77% ±6% |
| graph_noverify | 90% ±10% | 97% ±5% | 93% ±6% |
| graph_verify | 90% ±0% | 94% ±10% | 97% ±6% |

## Rule 8 comparison against `single`

| variant | group | verdict | recall gain | spread | confidence |
|---|---|---|---|---|---|
| graph_noverify | train | better | +13% | ±9% | ok |
| graph_noverify | heldout | better | +13% | ±6% | ok |
| graph_noverify | unseen | better | +29% | ±7% | ok |
| graph_verify | train | better | +18% | ±9% | ok |
| graph_verify | heldout | better | +7% | ±6% | ok |
| graph_verify | unseen | better | +29% | ±7% | ok |
