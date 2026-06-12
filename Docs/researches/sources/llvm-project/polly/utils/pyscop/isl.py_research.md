# Research: sources/llvm-project/polly/utils/pyscop/isl.py

## Purpose

`isl.py` provides lightweight Python ctypes bindings for `libisl.so` so Polly's old `pyscop` utilities can construct, print, transform, and compare ISL sets/maps from Python.

## Important APIs and Data Structures

Key classes are `Context`, `IslObject`, `BSet`, `Set`, `USet`, `BMap`, `Map`, `UMap`, `Dim`, and `Printer`. The `functions` and `keep_functions` tables dynamically attach ISL methods such as `union`, `intersect`, `apply`, `lexmin`, `domain`, `range`, `is_equal`, and `get_dim`. `dependences()` wraps `isl_union_map_compute_flow`.

## Control Flow

Objects either parse from a string in a default context or wrap an existing pointer. Method tables configure ctypes signatures, copy owned operands before mutating ISL calls, and convert returned pointers back to wrapper instances. Printing routes through `isl_printer_to_str`.

## Dependencies

It depends on Python `ctypes` and a loadable `libisl.so` with the expected C API.

## Integration Points

It is imported by `pyscop.py` and `jscop2iscc.py` to manipulate JSCoP domains, accesses, schedules, and dependence calculations.

## Risks

Pointer ownership and finalizers are fragile: `Context.__del__` and object frees rely on ctypes conventions. The binding is Python-2-era, exports only `Set`, `Map`, `Printer`, and `Context` despite using more classes, and assumes system ISL ABI compatibility.

## Test and Build Signals

Signals include successful import, construction/printing of set and map strings, correct union/apply/dependence results, and no crashes from double-free or stale context pointers.
