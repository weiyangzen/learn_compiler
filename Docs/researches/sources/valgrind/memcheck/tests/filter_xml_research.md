# Research: sources/valgrind/memcheck/tests/filter_xml

## Purpose

`sources/valgrind/memcheck/tests/filter_xml` is a test-output filter that normalizes XML-mode Valgrind output by removing volatile metadata. It is part of the Memcheck testsuite support layer rather than a program under test.

## Important APIs and Data Structures

The important interfaces are the script entry point, stdin/stdout pipeline behavior, and commands: sed, perl, dirname, filter_stderr, filter_xml_frames. The file has 54 lines and composes local filters or regex substitutions visible in the source.

## Control Flow

The script reads Valgrind/test output from its arguments or standard input, passes it through the listed filter pipeline, applies regex substitutions or deletions, and emits normalized output for comparison with expected files.

## Dependencies

It depends on the shell/tooling named in the source (sed, perl, dirname, filter_stderr, filter_xml_frames) and on relative paths to sibling filters remaining valid.

## Integration Points

It integrates with `.vgtest` cases and expected-output files by hiding nondeterministic addresses, counts, platform function names, XML metadata, duplicate stanzas, or OS-specific wording.

## Risks

The main risk is regex drift: if Valgrind output wording changes, the filter may either fail to normalize noisy text or accidentally hide a real diagnostic regression. Relative path changes can break composed filters.

## Test and Build Signals

Useful signals are running the associated `.vgtest` through the harness and spot-checking filtered stderr/stdout against expected files on at least one platform variant.
