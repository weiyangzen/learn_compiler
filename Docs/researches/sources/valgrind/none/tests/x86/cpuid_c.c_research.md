# Research: sources/valgrind/none/tests/x86/cpuid_c.c

## Purpose
This C file is the driver for a CPUID test. It calls assembly helpers for CPUID leaves 0 and 1 and prints the four returned words for each leaf.

## Important APIs/Data Structures
The external APIs are `get_cpuid0(unsigned int *buf)` and `get_cpuid1(unsigned int *buf)`, implemented in the companion assembly source. The global `unsigned int buf[4]` stores EAX, EBX, ECX, and EDX results.

## Control Flow
`main` calls `get_cpuid0`, prints `buf[0..3]`, then calls `get_cpuid1` and prints the same four slots. It then exits zero.

## Dependencies
The file depends on `<stdio.h>` and on the linked assembly definitions of `get_cpuid0` and `get_cpuid1`. It assumes the helpers populate a four-word buffer in architectural register order.

## Integration Points
This source integrates with `cpuid_s.S` at link time and with Valgrind's CPUID virtualization at runtime. The visible stdout is usually filtered because CPUID values vary by CPU and Valgrind configuration.

## Risks
The driver itself is simple, but it trusts the external helpers and does not validate buffer size. CPUID output is inherently machine-dependent, so raw stdout is unsuitable as a stable regression oracle without filtering or normalization.

## Test/Build Signals
A successful build links this file with the assembly helper source. A successful run prints two `cpuid words` lines. Runtime differences are expected across hosts; the important signal is that the calls complete and produce four words per queried leaf.
