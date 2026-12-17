# kasuc

Use kasuc when you want symbol score on monetary amounts to fail loudly in CI instead of quietly in production.

Symbol score checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about symbol score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kasuc/releases) and [wiki](https://github.com/tahuq/kasuc/wiki)

## Quick start

```sh
python -m kasuc sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/kasuc
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. Floating-point arithmetic cannot represent most decimal cents exactly.

## Example run

```
[WARN] kasuc amount=1 rounding rules (half-even vs half-up) change totals
[OK] kasuc amount=2 ISO 4217 codes change when currencies are redenominated
[WARN] kasuc amount=3 splitting an amount three ways must place the leftover cent 
[WARN] kasuc amount=4 a symbol like $ is shared by many currencies
[FIXABLE] kasuc amount=5 currencies have different minor units: JPY has none, KWD has
[WARN] kasuc amount=6 floating-point arithmetic cannot represent most decimal cent
[OK] kasuc amount=7 rounding rules (half-even vs half-up) change totals
[WARN] kasuc amount=8 ISO 4217 codes change when currencies are redenominated
[FIXABLE] kasuc amount=9 splitting an amount three ways must place the leftover cent 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
