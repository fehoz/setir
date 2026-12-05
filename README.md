# setir

This repository holds setir, a dependency-free Python helper that makes json watch on log files predictable.

setir: compact log utility for json watch (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about json watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/setir/releases) and [wiki](https://github.com/fehoz/setir/wiki)

## Usage

```sh
python -m setir input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because log rotation can split one event across two files. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/setir
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools.

## Example report

```
setir: line 1: ok - log rotation can split one event across two files
setir: line 2: warn - timestamps come in several formats in the same file once ser
setir: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
setir: line 4: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
setir: line 5: warn - time zones are often implied rather than written
setir: line 6: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
