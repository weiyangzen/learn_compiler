# Research: sources/llvm-project/polly/lib/Support/ISLTools.cpp

## Purpose
Implements Polly support utilities used by passes and diagnostics, including dumping, debug behavior, and ISL/LLVM helper glue.

## Important APIs/Data Structures
- Visible entry points/functions/classes: `foreachPoint`, `foreachPoint`, `flatCompare`, `structureCompare`, `orderComparer`, `printSortedPolyhedra`, `recursiveExpand`
- Visible data structures/types: `isl_dim_type`

## Control Flow
- Runtime behavior is organized around 7 visible function definitions. Local flow uses 19 `for` loops, 0 `while` loops, and 56 `if` tokens, indicating the main paths are validation/error checks around iterative constraint, schedule, printing, or pass-management operations.

## Dependencies
- Direct includes: `polly/Support/ISLTools.h`, `polly/Support/GICHelper.h`, `llvm/Support/raw_ostream.h`, `cassert`, `vector`
- Frequent local/external calls visible in this file: `unsignedFromIslSize`, `is_null`, `get_space`, `dim`, `assert`, `unite`, `wrap`, `empty`, `dumpPw`, `dumpExpanded`, `ctx`, `domain`

## Integration Points
- Integrated as shared support code used by Polly passes, debug/dump utilities, and ISL helper call sites.

## Risks
- Support utilities are shared by diagnostics and passes, so small behavior changes can have broad debugging or pass-pipeline impact.

## Test/Build Signals
- Build signal is successful Polly/LLVM compilation; behavioral signal comes from LLVM pass-pipeline tests and Polly diagnostics/codegen tests.

## Local Notes
- Source footprint: 920 lines in `ISLTools.cpp`.
- Local comment signal: ===------ ISLTools.cpp ----------------------------------------*- C++ -*-===//
- Local comment signal: // Part of the LLVM Project, under the Apache License v2.0 with LLVM Exceptions.
- Local comment signal: See https://llvm.org/LICENSE.txt for license information.
