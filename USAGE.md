# Using fanej-pragma-map

This usage guide shows how to run fanej-pragma-map on SQL statements, from a one-off pragma map check to a step in a CI job.

```sh
python -m fanej-pragma-map input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
