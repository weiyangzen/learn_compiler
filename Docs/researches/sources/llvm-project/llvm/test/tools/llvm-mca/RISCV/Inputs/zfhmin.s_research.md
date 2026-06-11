# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfhmin.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfhmin.s`
- Purpose: input file for `Zfhmin`, focused on half-precision memory access, moves, and conversions.
- Important symbols/configuration: includes `flh/fsh`, raw moves `fmv.x.h` and `fmv.h.x`, and conversions between `h`, `s`, and `d`, with both default and explicit rounding (`rup`) examples.
- Dependencies: requires `Zfhmin` support and FP register parsing.
- Integration role: complements `zfh.s` by covering the minimal half-precision extension’s non-arithmetic surface area.
- Risks: conversion coverage is selective and asymmetric; there are no integer conversion ops or negative immediates/offsets.
- Study notes: explicit rounding-mode variants are the most ABI/tooling-relevant part here because they validate optional operand parsing.
