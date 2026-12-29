# ShardWitness

[Release 0.1.0](https://github.com/rygraham20-cpu/shardwitness/releases/tag/shardwitness-v0.1.0) · [Interactive demo](https://rygraham20-cpu.github.io/shardwitness/) · [API guide](docs/guide.md) · [Starter issue](https://github.com/rygraham20-cpu/shardwitness/issues/1)

**Split a test suite across CI workers and check every assignment against the JUnit reports.**

Five tests were scheduled. Five passed. Did the refund test actually run? If two workers ran the same case, a green total can hide a missing one. ShardWitness uses a full reference run to build a deterministic schedule, then reconciles the identity, location and outcome of every reported test.

For maintainers moving a test suite to parallel jobs, reviewing a change to a test selector, or checking that an automated refactor preserved coverage of named cases. Local CLI and Python library. No service, credentials or runtime dependencies.

## Get started

For the CLI and library alone, run these commands in a Python 3.11+ virtual environment.

```sh
python -m pip install https://github.com/rygraham20-cpu/shardwitness/releases/download/shardwitness-v0.1.0/shardwitness-0.1.0-py3-none-any.whl
shardwitness --help
```

### Run the bundled examples

Download the [0.1.0 source archive](https://github.com/rygraham20-cpu/shardwitness/releases/download/shardwitness-v0.1.0/shardwitness-0.1.0.tar.gz) and extract it. Open a terminal in the directory with this README. Install Python 3.11 or newer. On Windows use `py` if needed. Create a virtual environment with `python -m venv .venv`. Activate with `source .venv/bin/activate` on macOS or Linux or `.venv\Scripts\activate.bat` in Windows Command Prompt.

```sh
python -m pip install .
shardwitness plan examples/baseline.xml --shards 2 > plan.json
shardwitness selectors plan.json 1
shardwitness audit plan.json 1=examples/job1.xml 2=examples/job2.xml
```

The selectors are `[["billing", "charge"], ["billing", "refund"]]`. The audit returns `"ok": true` for five cases. Both jobs have nine seconds of estimated work. Use a new plan file since shell redirection replaces its contents. In older Windows PowerShell use Command Prompt for UTF-8 redirection. To install offline, use `python -m pip install --no-index --no-deps shardwitness-0.1.0-py3-none-any.whl` from the downloaded wheel folder.

### Reproduce a silent omission

```sh
shardwitness audit plan.json 1=examples/job1.xml 2=examples/repeated.xml
```

Expected exit **1**. Both reports still total five tests. The JSON counts show `{"duplicate": 1, "missing": 1}`. The repeated test was cart.remove and cart.restore never appeared. To avoid exposing parameter values in CI logs append `--limit 0`.

## Integrate with your runner

1. Generate a complete, trusted baseline from one environment. For pytest use `python -m pytest --junitxml=baseline.xml` on your own suite. Keep one plan per platform and test configuration.
2. Run `shardwitness plan baseline.xml --shards 4 > plan.json` for four or more classes. Distribute that same plan to all jobs. Class grouping keeps fixtures together. Use `--group case` for independent cases or missing class names.
3. For job 1 read `shardwitness selectors plan.json 1` as JSON. Map identity pairs to your runner's trusted selectors. The tool never launches the tests. Keep the runner's own failure status.
4. Collect one JUnit file per numbered job, including failing runs. Audit them in a final job even if an upstream job fails. Omit missing jobs from the arguments to get explicit missing-job findings. A supplied nonexistent file is an input error.
5. Review intentional additions, removals and skips before replacing the reference. Never regenerate it from the partial run being audited.

```python
from pathlib import Path
from shardwitness import plan, audit

reference = plan([Path("examples/baseline.xml")], shards=2)
files = {1: Path("examples/job1.xml"), 2: Path("examples/job2.xml")}
assert audit(reference, files)["ok"]
```

## Runnable examples and performance

| Run from this checkout after installation | Decision |
| --- | --- |
| `python examples/guard.py` | Compare a correct partition with a duplicate that masks an omission. |
| `python -m pip install pytest` then `python examples/pytest_jobs.py` | Generate a real baseline, run two pytest jobs sequentially and reconcile the four cases. |
| `python examples/benchmark.py` | Simulate four workers with 20,000 historic durations and verify their reports. |

On the controlled skewed fixture, longest-job estimated load fell from 45,000 to 15,000 seconds compared with input-order round robin. Median planning plus reconciliation took 0.6175 seconds in the recorded run. **This is a scheduling model.** It excludes startup, worker variance and real execution. See [method and limits](docs/evaluation.md).

## When to choose it

[pytest-split](https://github.com/jerry-git/pytest-split) integrates directly with pytest. [RunSignal](https://github.com/SlightSignal/runsignal) tracks report history. Choose ShardWitness when CI already collects JUnit XML and you need a portable assignment file and a strict reconciliation step. Keep your current runner and add your own selector mapping.

Identity is exactly (classname, name). Duplicate baseline identities, ambiguous outcomes and empty reports are errors. Previous skips may remain skipped. Duplicate retries are findings. A test name can pass with a weak assertion. An XML file cannot prove execution or code coverage. Load estimates depend on representative baseline durations. No automatic test discovery, retries, rerouting, log storage or signature checks.

## More

[CLI, API, architecture and troubleshooting](docs/guide.md) · [Benchmarks and roadmap](docs/evaluation.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

Run `python -m unittest discover -v` from the source root. AI-assisted design, implementation, tests and documentation for Riley Graham's open-source initiative. [MIT](LICENSE).
