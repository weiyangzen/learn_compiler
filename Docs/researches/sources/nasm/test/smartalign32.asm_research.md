# Research: sources/nasm/test/smartalign32.asm

## Purpose
Smartalign package regression in BITS 32. It checks multiple alignmode policies and large alignment requests in the selected execution mode.

## Important APIs/Data Structures
%use smartalign, BITS, alignmode nop/generic/k7/k8/p6, ALIGN, and simple ADD instructions used as anchors.

## Control Flow
The file switches alignment strategy, emits one instruction, requests alignment, then repeats for several strategies and sizes.

## Dependencies
Depends on NASM standard macro package smartalign and core alignment emission.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
NOP pattern generation is architecture- and optimization-sensitive; large alignments can expose fill-size overflow bugs.

## Test/Build Signals
Metadata assembles to flat binary and compares smartalign output bytes.
