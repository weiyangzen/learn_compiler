# Research: sources/pahole/ostra/python/ostra.py

## Purpose
`ostra.py` implements the data model and plotting helpers used by OSTRA trace post-processing. It parses class field definitions, method definitions, encoded trace records, tracks value changes and call timings, and emits matplotlib plots for fields and methods.

## Important APIs/Data Structures
- `trace_points` records whether a field is captured on entry and/or exit hooks.
- `change_point` stores timestamp, value, and output page sequence for changed fields.
- `class_field` parses `.fields` metadata and optional text tables.
- `class_method` parses `.functions` metadata and tracks call counts, total time, last timestamp, per-call times, and exit counts.
- `class_definition` owns fields, methods, timestamps, parsing state, and trace parsing routines.
- Plot helpers include `pylab_formatter_*()`, `plot_field()`, `plot()`, and `class_method.plot()`.

## Control Flow
`class_definition` loads metadata files into dictionaries. `parse_file()` reads an encoded trace line by line, uses `parse_record()` to update field values and timestamps, optionally filters by object pointer, updates method begin/end timing, invokes an optional callback, then snapshots last values to detect future changes. Plotting walks accumulated field changes or method call times and writes PNGs.

## Dependencies
The module depends on `datetime.timedelta` and imports matplotlib lazily inside plotting functions. It uses Python 2-era APIs (`file()`, `dict.has_key()`) despite being used by a Python 3 shebang script in this tree.

## Integration Points
`ostra-cg` imports this module to parse class metadata and encoded trace records, generate HTML state transitions, and produce plots. The expected metadata filenames are `<class>.fields`, `<class>.functions`, and optional `<class>.fields.<field>.table`.

## Risks
Modern Python 3 incompatibilities are significant: `file()` and `has_key()` are not defined, and `int(nsec) / 1000` produces a float rather than integer microseconds. Plotting imports `matplotlib.mlab.std` and `mean`, APIs that may be absent in newer matplotlib releases. Object filtering uses a stack and can underflow if exits are unbalanced.

## Test/Build Signals
Unit tests should parse representative `.fields`, `.functions`, and trace lines, verify entry/exit timing accumulation, field-change tracking, object filtering, and current-method lookup. Integration tests should run through `ostra-cg` with plotting disabled or with a known-compatible matplotlib version.
