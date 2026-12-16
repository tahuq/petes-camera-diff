# petes-camera-diff

A tiny Python checker: camera diff for image metadata, readable in one sitting.

Camera diff checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about camera diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/petes-camera-diff/releases) and [wiki](https://github.com/tahuq/petes-camera-diff/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/petes-camera-diff
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m petes-camera-diff sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## The problem

EXIF orientation means stored pixels may be rotated relative to display. That alone justifies a check. Add the fact that EXIF date-times have no time zone unless the offset tags are present.

## Checks

- Metadata can leak location and device details when images are shared.
- XMP and IPTC can hold conflicting values for the same field.
- Resizing tools often drop metadata silently.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[FIXABLE] petes-camera-diff tag=1 EXIF orientation means stored pixels may be rotated relative
[WARN] petes-camera-diff tag=2 EXIF date-times have no time zone unless the offset tags are
[WARN] petes-camera-diff tag=3 metadata can leak location and device details when images ar
[FIXABLE] petes-camera-diff tag=4 XMP and IPTC can hold conflicting values for the same field
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
