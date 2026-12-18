# fanej-pragma-map

Need pragma map for SQL statements without pulling in a framework? fanej-pragma-map does that one job in plain Python.

fanej-pragma-map: compact sql utility for pragma map (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about pragma map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/fanej-pragma-map/releases) and [wiki](https://github.com/fehoz/fanej-pragma-map/wiki)

## Usage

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

## Why

Two details cause most bugs here. First, string literals may contain semicolons. Second, identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/fanej-pragma-map
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters.

## Example report

```
fanej-pragma-map: statement 1: fix - string literals may contain semicolons
fanej-pragma-map: statement 2: fix - identifier quoting differs between dialects (double quotes, 
fanej-pragma-map: statement 3: ok - a trailing semicolon is optional in some clients and require
fanej-pragma-map: statement 4: warn - keywords are case-insensitive but identifiers may not be
fanej-pragma-map: statement 5: ok - NULL comparisons need IS NULL, not =
fanej-pragma-map: statement 6: fix - comments can hide parts of a statement from naive splitters
fanej-pragma-map: statement 7: ok - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
