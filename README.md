# guxok

Need status score for log files without pulling in a framework? guxok does that one job in plain Python.

guxok: compact log utility for status score (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about status score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/guxok/releases) and [wiki](https://github.com/fehoz/guxok/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/guxok
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m guxok input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Why

The tool exists because log rotation can split one event across two files. A related trap is that time zones are often implied rather than written.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools.

## Example report

```
guxok: line 1: warn - log rotation can split one event across two files
guxok: line 2: ok - time zones are often implied rather than written
guxok: line 3: ok - timestamps come in several formats in the same file once ser
guxok: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
guxok: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
guxok: line 6: fix - multi-line stack traces break line-oriented tools
guxok: line 7: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
