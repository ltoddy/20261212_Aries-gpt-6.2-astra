# Aries on SWE-bench Lite: a single attempt with file tools

**Author:** [LiuTao](https://github.com/ltoddy) · **Project:** [Aries](https://github.com/ltoddy/aries) · **Configured model:** `gpt-6.2-astra`

Aries resolved **214 of 300 instances (71.33%)** on the SWE-bench Lite test split with one attempt per instance. It produced 274 nonempty patches. The local SWE-bench harness graded all 274: 214 resolved and 60 unresolved. The other 26 instances had no prediction and remain in the denominator. These are local harness results, not a maintainer verification.

## What the solver could see and do

The runner pins the dataset and Aries executable by SHA-256. For solving, it reads exactly four dataset fields: `instance_id`, `repo`, `base_commit`, and `problem_statement`. The first three identify the task and its checkout; only the problem statement is appended to the common repair instructions. The reference patch, hints, test patch, and `FAIL_TO_PASS` / `PASS_TO_PASS` lists are not passed to the solver.

Before prompting, the controller fetches the specified base commit and checks that the workspace reproduces its Git tree. Git metadata stays outside the workspace. Each instance gets a fresh Aries Agent Client Protocol (ACP) session. A model adapter offers six file tools: `Glob` and `Grep` to locate relevant files or text, `Read` to inspect them, and `Edit`, `MultiEdit`, and `Write` to change files. The adapter checks tool names, arguments, and workspace paths before dispatch and rejects writes to recognized test paths. The agent can inspect baseline files, including existing tests, but has no shell, test runner, browser, or general network tool. The controller's baseline fetch and the adapter's model requests are not agent browsing. The OpenAI-compatible provider setting identifies the API interface; it does not establish who made the model.

**One attempt means one task prompt, not one model call.** Within the session, Aries can inspect a tool result and choose the next action. The runner reserves each instance before solving and skips existing reservations on restart, including failures. The local records contain 300 distinct instance and session IDs, each with a prompt reservation. There is no sampling of alternate patches or selection against grader feedback. To freeze a prediction, the solver requires a completed turn, an observed edit, a nonempty diff against the baseline, and an observed edit path for every changed file.

The 300 local trajectories record 2,659 distinct tool calls, counting each call ID once per session rather than counting status updates as new actions. Of these, 1,195 were `Read`, 1,102 `Grep`, 53 `Glob`, 200 `Edit`, and 109 `MultiEdit`; `Write` was available but not called. These counts describe observable actions, not successful edits or private model reasoning. No task text, tool payloads, or patch contents are reproduced here.

## Grading and results by repository

The grader takes the frozen prediction and the full evaluation row. It uses the SWE-bench 5.0.2 harness to evaluate the patch in the instance's Linux/amd64 Docker image with a 600-second timeout. A grading retry reuses the same inputs; it does not request a new patch.

To build the table, we grouped local attempt records by their `repo` field and matched their instance IDs against the harness report under `run/results/`. We cross-checked the submitted IDs against `run/all_preds.jsonl` and the outcomes against `run/verdicts/`. Each rate uses **all instances in that repository** as its denominator.

| Repository | Instances | Patches | Resolved | Unresolved patch | Missing prediction | Resolved / instances |
|---|---:|---:|---:|---:|---:|---:|
| astropy/astropy | 6 | 6 | 5 | 1 | 0 | 83.33% |
| django/django | 114 | 99 | 87 | 12 | 15 | 76.32% |
| matplotlib/matplotlib | 23 | 23 | 20 | 3 | 0 | 86.96% |
| mwaskom/seaborn | 4 | 4 | 3 | 1 | 0 | 75.00% |
| pallets/flask | 3 | 2 | 1 | 1 | 1 | 33.33% |
| psf/requests | 6 | 5 | 1 | 4 | 1 | 16.67% |
| pydata/xarray | 5 | 4 | 2 | 2 | 1 | 40.00% |
| pylint-dev/pylint | 6 | 6 | 5 | 1 | 0 | 83.33% |
| pytest-dev/pytest | 17 | 16 | 12 | 4 | 1 | 70.59% |
| scikit-learn/scikit-learn | 23 | 22 | 17 | 5 | 1 | 73.91% |
| sphinx-doc/sphinx | 16 | 15 | 10 | 5 | 1 | 62.50% |
| sympy/sympy | 77 | 72 | 51 | 21 | 5 | 66.23% |
| **Total** | **300** | **274** | **214** | **60** | **26** | **71.33%** |

## Where the run fell short

- **No patch (26).** Twelve attempt records report a failed model stream, eleven a timeout, and one a timeout at the model adapter. Two stop at prompt reservation with no terminal reason recorded. None of the 26 produced a frozen prediction; they are not empty patches submitted for grading. Django accounts for 15 of the 26 missing predictions.
- **Patch applied but did not resolve the instance (60).** The grader reports successful patch application for all 274 predictions. Among the 60 unresolved cases, its test-status records list failures only in `FAIL_TO_PASS` for 49, in both `FAIL_TO_PASS` and `PASS_TO_PASS` for seven, and only in `PASS_TO_PASS` for four. Those categories come from post-hoc grading, not solver inputs. The aggregate harness report also flags three of the 60 as ambiguous (two with no tests collected, one with a missing module); these are not three additional failures. A recorded test failure is not by itself a diagnosis of the patch.

The distinction matters: **214/274 (78.10%)** describes only cases that produced patches, not the benchmark score. SymPy has the largest count of graded unresolved patches (21); Django has the largest count of missing predictions (15). The two counts describe different failure stages. Repository percentages, especially those based on three to six instances, should not be read as stable estimates of project difficulty. This single run has no comparison with test execution enabled or with retries, so it cannot establish how either change would affect the score.
