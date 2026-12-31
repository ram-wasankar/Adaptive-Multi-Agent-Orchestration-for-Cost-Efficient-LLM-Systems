# Adaptive Multi-Agent Orchestration for Cost-Efficient LLM Systems

Run a workflow over a set of model endpoints, validate each response, and try another model when an answer fails. Each task declares what it depends on. The engine passes those outputs downstream and records calls, retries, and spend against the workflow budget.

## Offline routing comparison

The test set contains 300 synthetic extraction, arithmetic, and reasoning tasks. Model outputs and prices are scripted, and responses are checked against known answers. The engine also supports live endpoints, but the results below are from offline replay.

| Policy | Exact matches | Calls per task | Model calls | Modeled cost |
| --- | ---: | ---: | ---: | ---: |
| Always small | 157 / 300 | 1.00 | 300 | 0.0017965 |
| Always large | 291 / 300 | 1.00 | 300 | 0.0269475 |
| Cheap-first cascade | 299 / 300 | 1.58 | 474 | 0.0083838 |
| Calibrated routing | 299 / 300 | 1.07 | 322 | 0.0137054 |

Calibrated routing spent 49.14% less than always-large in the replay. The cheap-first cascade reached the same number of exact matches at a lower modeled cost, with 152 more calls (474 versus 322). The totals count every model call, so a policy can exceed 300 calls on 300 tasks.

In a separate 12-task workflow, passing only direct dependencies reduced transmitted context from 80,765 to 12,230 characters (84.9% less).

## Run the experiments

Requires Python 3.11+. From the repository root:

```sh
python -m unittest discover -s tests -v
```

To rerun the experiments, first back up any local results in `results/offline/`. The commands below can overwrite them.

```sh
python -m evaluation.run
python -m evaluation.context_study
python -m evaluation.sensitivity
```

These commands use the standard library and do not call live model endpoints.

### Regenerate the chart and Markdown report

Install Matplotlib as described in the [usage guide](docs/USAGE.md), then run:

```sh
python -m evaluation.report
```

### Live endpoints

To try a live endpoint, start with the [example configuration](examples/config.example.json) and [two-task workflow](examples/workflow.json). The [usage guide](docs/USAGE.md) shows how to configure and run them.

## Inspect the offline results

The [case study](CASE_STUDY.md) explains the design and tradeoffs. The [evaluation protocol](docs/EVALUATION.md) describes how the fixtures were made, and the [results](results/offline/RESULTS.md) include the full comparison and ablations. Preview the first [trace](results/offline/traces.jsonl) without loading the entire file:

```sh
head -n 1 results/offline/traces.jsonl | python -m json.tool
```
