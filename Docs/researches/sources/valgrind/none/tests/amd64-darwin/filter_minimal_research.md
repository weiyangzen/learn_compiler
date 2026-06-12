# Research: sources/valgrind/none/tests/amd64-darwin/filter_minimal

## Purpose
Provides a minimal stderr normalization filter for AMD64 Darwin tests while intentionally preserving lines beginning with `--`.

## Important APIs/Data Structures
The shell pipeline uses Perl substitutions to remove Valgrind pid tags, normalize hexadecimal addresses, and suppress selected shell abnormal-termination messages. A final `sed` normalizes the reported main-thread stack size.

## Control Flow
Input flows through several filters: remove `==pid==` and `**pid**`, replace addresses with `0x........`, drop known termination-message lines, and replace variable stack-size numbers with ellipses.

## Dependencies
Depends on `/bin/sh`, `dirname`, `perl`, and `sed`.

## Integration Points
Distributed by `amd64-darwin/Makefile.am` and referenced by Darwin-specific `.vgtest` files that need less aggressive filtering than the common stderr filter.

## Risks
The comment notes that removing lines beginning with `--` would break a specific testcase pattern, so future filter broadening is risky. The abnormal termination message list is tied to bash wording.

## Test/Build Signals
Useful signal is stable filtered stderr across PIDs, addresses, stack sizes, and bash versions. Over-filtering would hide meaningful regressions; under-filtering yields noisy diffs.
