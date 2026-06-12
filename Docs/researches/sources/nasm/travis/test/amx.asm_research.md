# Research: sources/nasm/travis/test/amx.asm

## Purpose
Broad AMX instruction matrix covering tile configuration, tile load/store, AMX_INT8/BF16/FP16/COMPLEX/TF32/FP8, AVX512 row conversion, obsolete transpose forms, and tilerelease.

## Important APIs/Data Structures
Defines macro amx that parameterizes tmm/zmm registers, uses %rep 8 to rotate register triples, warning controls for obsolete-removed instructions, and many AMX mnemonics with [rax], [rax+rdx], and [rax+rdx*2].

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
AMX instruction availability is changing; obsolete-removed warning policy and register-class validation are high-risk surfaces.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
