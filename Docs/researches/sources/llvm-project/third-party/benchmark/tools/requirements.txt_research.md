# Research: sources/llvm-project/third-party/benchmark/tools/requirements.txt

## Purpose
This file pins Python dependencies for Google Benchmark tooling.

## Important APIs/data structures
It specifies `numpy == 1.25` and `scipy == 1.10.0`.

## Control flow
There is no control flow; package installers consume the requirement lines.

## Dependencies
The pinned packages support `tools/gbench/report.py`, which imports NumPy `array`, SciPy `gmean`, and SciPy `mannwhitneyu`.

## Integration points
Development and CI environments that run comparison-tool tests should install these requirements to get consistent numerical and statistical behavior.

## Risks
The strict pins can conflict with newer Python environments or dependency resolvers. Conversely, loosening them may alter formatting-sensitive p-value or geomean test expectations.

## Test/build signals
Successful installation enables the Python report tests. Missing or incompatible SciPy/NumPy packages will fail imports in `gbench.report`.
