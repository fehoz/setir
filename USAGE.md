# Using setir

This usage guide shows how to run setir on log files, from a one-off json watch check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
