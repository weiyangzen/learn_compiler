# Research: sources/uclibc-ng/libc/string/ia64/softpipe.h

## Purpose
Documents and centralizes the assumed load latency used by IA-64 hand-written string and memory assembly software pipelines.

## Important APIs/Data Structures
The single exported configuration macro is `MEMLAT`, defaulting to 6 if the including assembly file has not already defined it. It is a preprocessor input, not a C symbol.

## Control Flow
There is no runtime control flow. Include-time logic checks `#ifndef MEMLAT` and provides the default latency value used to size rotating-register schedules.

## Dependencies
It is included by IA-64 assembly implementations that need a shared memory-latency assumption. The comments state the default assumes L2-cache residency, while some functions override it for L1D-oriented loops.

## Integration Points
The header is an integration parameter for IA-64 `mem*` and `str*` routines; changing it alters generated instruction schedules and register rotation pressure.

## Risks
A too-low latency can create load-use hazards or performance regressions; a too-high latency can over-expand software pipelines. It also relies on each assembly file defining `MEMLAT` before inclusion when a tuned value is required.

## Test/Build Signals
Build validation is preprocessing/assembling IA-64 string objects. Runtime signal is performance and correctness across aligned, unaligned, cache-hot, and cache-cold memory cases.
