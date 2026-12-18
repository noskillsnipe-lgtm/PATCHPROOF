# PATCHPROOF
PatchProof is an AI assisted Python debugging platform that identifies potential bugs, generates reproduction tests, proposes patches, and verifies fixes automatically.
roject goal

Understanding unfamiliar code and checking whether a fix works can take considerable time. PatchProof brings code analysis, test results, proposed changes, and verification evidence into one dashboard.

## Dashboard features

- Paste Python code or select a local `.py` file.
- View syntax diagnostics with line numbers.
- Review reported findings and proposed code changes.
- Inspect test results, verification status, and confidence scores.
- Browse previous runs and benchmark summaries.

## Verification overview

The project uses five checks to evaluate proposed fixes.

| Check | Purpose |
| --- | --- |
| G1 | Confirm the reproduction test changes from failing to passing. |
| G2 | Check for new failures in existing tests. |
| G3 | Check that existing tests remain intact. |
| G4 | Check that repeated test runs produce consistent results. |
| G5 | Check the size and scope of the proposed change. |

## Recorded benchmark results

The project's recorded benchmark covered eight Python repositories. Five contained deliberately introduced bugs and three were clean controls.

| Metric | Recorded result |
| --- | --- |
| Seeded bugs | 12 |
Reproduced bugs | 11 |
| Verified fixes | 8 |
| Verified fix rate | 66.7% |
| False positives on clean controls | 0 |

These figures describe one recorded benchmark run and may vary with the model and environment.

## Limitations

- The current workflow focuses on Python and pytest.
- Automated checks cannot establish that every possible bug has been found.
- Confidence scores summarize the checks performed and do not guarantee correctness.
- Live model responses can vary between runs.
