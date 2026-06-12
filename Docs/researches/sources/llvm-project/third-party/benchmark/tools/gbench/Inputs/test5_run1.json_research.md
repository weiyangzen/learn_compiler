# Research: sources/llvm-project/third-party/benchmark/tools/gbench/Inputs/test5_run1.json

## Purpose
This fixture is the contender seed for the many-repetition U-test case. It is duplicated 1000 times in memory and compared with `test5_run0.json`.

## Important APIs/data structures
It contains one `BM_ManyRepetitions` row with timing fields and a time unit. The values are intentionally opposite in scale from the baseline to produce clear p-values and geomean changes.

## Control flow
The unit test loads the row, expands it into a 1000-element benchmark list, and feeds it to `get_difference_report` with U-test enabled.

## Dependencies
It depends on the same benchmark name and time unit as `test5_run0.json`. Statistical output depends on SciPy and NumPy behavior through `report.py`.

## Integration points
This fixture validates high-repetition U-test reporting and the absence of the low-sample warning.

## Risks
Numeric or unit changes can alter expected p-values, deltas, and geomean fields. A name mismatch would remove the comparison partition.

## Test/build signals
Passing confirms the many-repetition contender data still produces the expected significant U-test output.
