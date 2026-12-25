# Purple-Team Detection Lab

A small, dependency-free Python tool that turns the results of a purple-team
exercise into a measured detection-coverage picture: it ingests synthetic
atomic-test-style events, maps each technique to its MITRE ATT&CK tactics,
scores coverage per tactic, flags the techniques that were never detected,
and generates a Markdown incident/coverage report with prioritized next
actions.

It does **not** execute techniques, touch a network, or talk to a SIEM. The
input is a JSON record of exercises you already ran in a lab; the output is
the honest scorecard. All bundled data is synthetic, with fictional hosts.

## Why this exists

Purple-team exercises often end with a spreadsheet and a feeling. This lab
makes the outcome reproducible: the same event file always produces the same
coverage numbers, the same gap list (worst severity first), and the same
report, so a re-test after tuning a detection can be diffed against the
previous run. A `--fail-under` gate lets CI fail when coverage regresses.

## Architecture

```text
events.json ──► engine.validate_events ──► engine.score_coverage ──► report.render_markdown
                     │                            │                        │
                     │  strict schema,            │  per-tactic coverage,  │  summary, tactic table,
                     │  all errors collected      │  gap techniques,       │  gap table, undetected
                     │                            │  untested tactics      │  timeline, next actions
                     ▼                            ▼                        ▼
                catalog.py: documented subset of MITRE ATT&CK Enterprise
                (14 tactics, 31 techniques; unmapped IDs are reported, not dropped)
```

- `purple_team_lab/catalog.py` — tactic/technique mapping. A technique in
  several tactics (e.g. T1078 Valid Accounts) counts toward each, mirroring
  ATT&CK itself.
- `purple_team_lab/engine.py` — ingestion, validation (required fields,
  ATT&CK ID format, severity enum, ISO 8601 timestamps, duplicate IDs), and
  coverage scoring. Status thresholds: covered ≥ 80%, partial ≥ 50%,
  gap < 50%, untested = no executions.
- `purple_team_lab/report.py` — deterministic Markdown report generation.
- `purple_team_lab/cli.py` — command-line interface (Markdown or JSON out).
- `data/sample_events.json` — bundled synthetic exercise: 20 events,
  3 fictional lab hosts, 12 tactics exercised.

Python 3.11+, standard library only. No dependencies to install.

## Quick start

```bash
# Run the bundled synthetic exercise
python -m purple_team_lab --sample

# Score your own exercise and write the report to a file
python -m purple_team_lab --input data/sample_events.json --output report.md

# Machine-readable summary
python -m purple_team_lab --input data/sample_events.json --format json

# CI gate: fail if technique coverage drops below 80%
python -m purple_team_lab --input data/sample_events.json --fail-under 80
```

## Input format

A JSON list of events, or an object with an `events` list. Required fields:
`id`, `timestamp` (ISO 8601), `technique_id` (e.g. `T1059.001`), `host`,
`detected` (boolean). Optional: `severity`
(`low`/`medium`/`high`/`critical`), `detection_source`, `atomic_test_id`,
`description`. Invalid files are rejected with every problem listed at once
and exit code 2.

## Measured results

Verified locally on Linux, Python 3.12.3:

- **32 unit tests, all passing** (`python -m unittest discover -s tests`),
  covering validation, catalog mapping, coverage thresholds, gap ordering,
  report sections, and CLI behaviour including the coverage gate.
- Sample run (`python -m purple_team_lab --sample --output report.md`):

```text
Wrote markdown report to report.md: 12/20 events detected, 60.0% technique coverage, 8 gap technique(s).
```

Sample report excerpt (real output, trimmed):

| Tactic | ID | Techniques tested | Techniques detected | Coverage | Events detected | Status |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Initial Access | TA0001 | 2 | 2 | 100.0% | 2/2 | Covered |
| Execution | TA0002 | 3 | 2 | 66.7% | 2/3 | Partial |
| Defense Evasion | TA0005 | 4 | 2 | 50.0% | 2/4 | Partial |
| Lateral Movement | TA0008 | 1 | 0 | 0.0% | 0/1 | Gap |
| Exfiltration | TA0010 | 1 | 0 | 0.0% | 0/1 | Gap |
| Reconnaissance | TA0043 | 0 | 0 | n/a | 0/0 | Untested |

Top gaps in the sample, worst severity first: T1548.002 (Bypass UAC,
critical), T1567.002 (Exfiltration to Cloud Storage, critical), T1021.001
(Remote Desktop Protocol, high), T1070.001 (Clear Windows Event Logs, high).
CI runs the test suite and a CLI smoke test on Windows, macOS, and Ubuntu
with Python 3.11 and 3.12.

## Honest limitations

- The catalog is a documented subset (31 techniques), not the full ATT&CK
  knowledge base. Unknown technique IDs still score, under `Unmapped`.
- "Detected" is whatever the exercise recorded; this tool cannot verify that
  an alert actually fired in your stack.
- Coverage counts a technique as covered after one detected execution. It
  says nothing about detection quality, alert fidelity, or time to detect.

## License

MIT. See [LICENSE](LICENSE).
