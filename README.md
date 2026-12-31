# artifact-retention-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check artifact-retention-check`. This repository is archived.

Check build artifact retention policies for expiry, owner, and sensitive output risks.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `retention-forever` | high | Artifact retention is unbounded | Set retention window |
| `unknown-owner` | medium | Artifact owner missing | Assign artifact owner |
| `secrets-possible` | low | Secrets may be in artifacts | Scan and redact artifacts |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/artifact-retention-check.git
cd artifact-retention-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
artifact logs retention forever owner unknown secrets possible
```

```bash
artifact-retention-check examples/sample.txt
```

```text
# artifact-retention-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `retention-forever` in `line:1`: artifact retention is unbounded
  - recommendation: set retention window
- **medium** `unknown-owner` in `line:1`: artifact owner missing
  - recommendation: assign artifact owner
- **low** `secrets-possible` in `line:1`: secrets may be in artifacts
  - recommendation: scan and redact artifacts
```

A record that passes every check looks like this:

```text
artifact logs retention 14d owner devex secrets none
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/artifact_retention_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
