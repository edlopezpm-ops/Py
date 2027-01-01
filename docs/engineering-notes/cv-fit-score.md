<!-- (kommiBo) Source-reviewed learning recipe; synthetic examples only. -->
# Interpret the bounded lexical fit score

Compare full overlap, no overlap and an empty vacancy. This is a bounded keyword-coverage heuristic with recommendation thresholds, not a calibrated hiring probability.

Source: [assess_fit](../../cv-local-generator/cv_app.py#L353). The example follows the checked-in implementation; it does not change that implementation.

Run from the repository root:

    python docs/examples/cv-fit-score.py

See the complete [runnable example](../examples/cv-fit-score.py). It uses synthetic values and the Python standard library.

Expected result: "complete=96/Proceed; absent=8/Pause; empty vacancy=8 with no keywords".

Limit: The floor is 8 and ceiling 96; recommendations use thresholds 72 and 48. Qualifications, eligibility and recruiter decisions are beyond lexical overlap.

## Check when rounding changes the recommendation

Eight matches out of 17 score 47 and stay in `Pause`. Ten out of 21 cover
about 47.62% of the vacancy. The helper rounds that percentage to 48 before
choosing `Review`. Both raw percentages are below 48%.

Run `python -B` from the repository root and paste this block. The
[example loader](../examples/_cv_source.py) imports the actual helper.
Fixed-width tokens keep one synthetic keyword from matching part of another.

```python
import sys
sys.path.insert(0, "docs/examples")
from _cv_source import cv

# (kommiBo) Check the input counts as well as the reported decision.
for hits, total, expected in [(8, 17, (47, "Pause")), (10, 21, (48, "Review"))]:
    terms = [f"topic{i:02d}" for i in range(total)]
    core = {"cv": " ".join(terms[:hits]), "experience": ""}
    result = cv.assess_fit(core, " ".join(terms))
    assert len(result["keywords"]) == total
    assert len(result["matched_keywords"]) == hits
    assert (result["score"], result["recommendation"]) == expected
    print(hits, total, result["score"], result["recommendation"])
```

For review evidence, record the repository SHA, Python version, command, exit status and observed output. A passing example establishes only the behavior asserted here. See the [source and review map](README.md).
