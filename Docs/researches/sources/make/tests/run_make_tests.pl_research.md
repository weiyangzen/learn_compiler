# Research: sources/make/tests/run_make_tests.pl

## Purpose
GNU Make-specific test-suite driver layered on top of the generic `test_driver.pl`. It defines Make-aware options, creates temporary makefiles, runs the selected Make binary, substitutes portable placeholders, discovers Make capabilities, and configures valgrind/Purify support.

## Important APIs/Data Structures
Important APIs include `valid_option`, `subst_make_string`, `run_make_test`, `add_options`, `create_command`, `run_make_with_options`, `set_defaults`, `find_prog`, `get_config`, `set_more_defaults`, and `setup_for_test`. Shared state includes `%FEATURES`, `%DEFVARS`, `@make_command`, `$make_path`, `$makefile`, `$mkpath`, `$make_name`, `$helptool`, expected error strings, and valgrind/Purify fields.

## Control Flow
Startup loads `test_driver.pl`, then the generic `toplevel` calls `set_defaults`, parses command-line options, and calls `set_more_defaults`. Defaults probe locale-sensitive error strings, Make path, shell path, version, command name, feature list, default variables, and parallel job support. `run_make_test` writes a temporary makefile when requested, substitutes tokens such as `#MAKE#`, `#PERL#`, `#PWD#`, and `#HELPER#`, runs Make through `run_make_with_options`, then compares the log against expected output.

## Dependencies
Depends on Perl `FindBin`, `File::Spec`, `Cwd`, optional `POSIX`, the adjacent `test_driver.pl`, generated `config-flags.pm`, a working GNU Make binary, shell tools, and optional valgrind/Purify.

## Integration Points
This is the API imported by individual Make test scripts. It connects generic test isolation/comparison to Make-specific command construction and feature probing.

## Risks
Risks include shell quoting differences, VMS-specific option rewriting, reliance on Make itself to report `$(MAKE)` and `$(SHELL)`, locale-sensitive error string discovery, stale `config-flags.pm`, and timeouts disabled under valgrind. The command can be either a string or array ref, so callers can accidentally reduce portability by using string options.

## Test/Build Signals
Signals include successful `run_make_tests` execution, accurate feature detection, expected failures for missing commands/read-only files, valgrind log creation when requested, and recursive tests that depend on `#MAKEPATH#`, `#MAKE#`, and `.FEATURES` substitutions.
