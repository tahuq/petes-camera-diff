# Using petes-camera-diff

This usage guide shows how to run petes-camera-diff on image metadata, from a one-off camera diff check to a step in a CI job.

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
