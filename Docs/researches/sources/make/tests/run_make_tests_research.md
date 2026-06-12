# Research: sources/make/tests/run_make_tests

## Purpose
Thin launcher for the GNU Make test suite, delegating execution to the Perl driver next to it.

## Important APIs/Data Structures
Its effective API is the command-line interface of `run_make_tests.pl`; the wrapper invokes Perl with warnings enabled and forwards all arguments unchanged.

## Control Flow
The shell replaces the wrapper process with the Perl process, so exit status and signals come from the Perl test driver.

## Dependencies
Depends on `/bin/sh`, `perl`, and the adjacent `run_make_tests.pl` file.

## Integration Points
Provides the stable executable entry point expected by developers and automation while keeping the real implementation in Perl.

## Risks
Risks are limited to path assumptions: it expects to be run from the tests directory or a layout where `./run_make_tests.pl` resolves correctly.

## Test/Build Signals
Test signal is simply that invoking `tests/run_make_tests` reaches the Perl test driver and preserves options such as `-make`, `-verbose`, and test names.
