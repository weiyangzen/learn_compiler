# Research: sources/nasm/travis/test/apx-cond.asm

## Purpose
This 64-bit binary fixture validates APX encodings for legacy conditional instructions promoted into APX forms. It covers `cmovcc` aliases and `cmpccxadd` conditional add instructions.

## Important APIs/Data Structures
The `%macro testcase 2` macro provides the source/reference duality. Each row stores an expected byte list and the assembly form that should produce it. The `cmovcc` data covers condition aliases such as `cmovb/cmovnae`, `cmovbe/cmovna`, `cmovnz/cmovne`, and `cmovz/cmove`. The `cmpccxadd` data covers 32- and 64-bit memory-update forms for condition mnemonics such as `cmpbexadd`, `cmpbxadd`, `cmplexadd`, `cmpnlexadd`, and `cmpzxadd`.

## Control Flow
The file starts with macro setup and `bits 64`, then runs a condition-code matrix. For `cmovcc`, each section checks legacy register destinations, APX three-operand NDD forms, and REX2 EGPR destination forms. The later `cmpccxadd` section checks memory destinations with normal and EGPR addressing.

## Dependencies
Dependencies are NASM macro processing, APX/REX2 register encoding, EVEX NDD support, condition-code alias normalization, and binary output mode. There are no includes.

## Integration Points
The paired `apx-cond.json` descriptor runs the fixture in `SRC` and `BIN` modes. This file is a regression surface for instruction-table entries that preserve legacy conditional semantics while adding APX destination/register forms.

## Risks
Alias handling is a major risk: multiple mnemonics intentionally encode to the same bytes. APX NDD operand ordering is another risk because the new destination does not follow old two-operand `cmov` semantics. For `cmpccxadd`, memory update encodings must not be confused with ordinary conditional moves.

## Test/Build Signals
The build signal is that `-O0 -DSRC` produces the same binary as `-O0 -DBIN`. Differences point to condition-code mapping, REX2/EVEX prefix construction, operand-size selection, or APX instruction availability.
