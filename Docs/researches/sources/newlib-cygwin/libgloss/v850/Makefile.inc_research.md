# Research: sources/newlib-cygwin/libgloss/v850/Makefile.inc

## Purpose

This automake fragment defines the V850 libgloss build products: the startup object and the simulator support archive.

## Important APIs/Data Structures

- Adds `%D%/crt0.o` to `multilibtool_DATA`.
- Adds `%D%/crt0.S` to `libobjs_a_SOURCES`.
- Builds `%D%/libsim.a` from V850 syscall wrappers, `crt1.c`, `trap.S`, and heap/time/process stubs.

## Control Flow

During automake generation, the `%D%` and `%C%` substitutions expand to the V850 source/build context. The listed C and assembly files become archive members for the simulator library.

## Dependencies

The fragment depends on the top-level libgloss automake variables `multilibtool_DATA`, `libobjs_a_SOURCES`, and `multilibtool_LIBRARIES`.

## Integration Points

It is the integration point that ties all V850 files in this work item into the build. Adding or removing a syscall wrapper requires updating this source list.

## Risks

A missing source entry can leave newlib symbols unresolved at link time. A stale entry can break dist builds. The startup object and libsim archive must stay consistent with the linker scripts used by V850 tests.

## Test/Build Signals

Build signals are automake output containing `crt0.o` and `libsim.a`, successful archive creation, and V850 simulator links resolving `_read`, `_write`, `_sbrk`, `_exit`, and `___trap0`.
