# Research: sources/llvm-project/polly/utils/pyscop/pyscop.py

## Purpose

`pyscop.py` provides small JSCoP and transformation helpers for Python scripts experimenting with Polly schedule transformations.

## Important APIs and Data Structures

`Scop` loads and stores JSCoP JSON and exposes `statements`. `Transforms.getInterchange()` builds an ISL map that swaps two schedule dimensions. `Transforms.getStripMine()` builds an ISL map that expands one dimension into an outer tile coordinate and original coordinate constrained by a factor.

## Control Flow

`Scop.__init__()` opens a JSON file and stores the decoded object. The transform helpers construct dimension variable names, rewrite selected positions, format ISL map strings, and return `Map` instances from the local ISL binding.

## Dependencies

It depends on Python `json` and `from isl import *`, meaning the adjacent ctypes binding and `libisl.so` must be available.

## Integration Points

The module is a scripting layer above `pyscop/isl.py` for prototyping schedule transformations on JSCoP descriptions.

## Risks

`changedDims = dims` aliases the same list, which is intentional enough here but easy to misread. Inputs are not bounds-checked, and Python 2/old ISL binding assumptions limit portability.

## Test and Build Signals

Signals include loading representative JSCoP files, producing valid interchange and strip-mining maps, and applying those maps through the local ISL wrappers without parse errors.
