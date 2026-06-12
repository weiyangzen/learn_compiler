# Research: sources/valgrind/none/tests/amd64/filter_inf_nan

## Purpose

This shell script normalizes libc spelling differences for infinity and NaN in floating-point test output. It maps several case and word-length variants to the lowercase forms expected by tests.

## Important APIs/Data Structures

- Shebang: `#! /bin/sh`.
- A pipeline of four `sed` substitutions:
  - `-[Ii]nfinity` to a padded `-inf`.
  - `[Ii]nfinity` to a padded `inf`.
  - `Inf` to `inf`.
  - `NaN` to `nan`.
- Ends with `exit 0`, so successful filtering always returns zero if the shell reaches the end.

## Control Flow

The script reads stdin, pipes it through each `sed` substitution in sequence, writes normalized output to stdout, and exits zero. It has no branching or argument handling.

## Dependencies

- Requires `/bin/sh` and `sed`.
- Assumes POSIX-compatible basic substitution syntax.
- No local project headers or compiled components are involved.

## Integration Points

- Used as an output filter for floating-point tests where libc may print `Inf`, `Infinity`, `infinity`, or `NaN`.
- Supports deterministic expected-output comparison across Solaris-like and other libc variants.
- Can be composed with other test filters through stdin/stdout.

## Risks

- The replacements include spaces before `inf`/`-inf`, so column-sensitive output must expect that padding.
- The simple `Inf` substitution is broad and can alter any matching substring, not just standalone tokens.
- Always exiting zero may hide upstream `sed` pipeline errors in unusual shell environments.

## Test/Build Signals

- Build signal: no compilation; shell syntax validity is enough.
- Runtime signal: input containing `Infinity`, `infinity`, `Inf`, or `NaN` is normalized to expected lowercase spellings.
- Failure signal: unnormalized spellings in output indicate a filter path, sed, or pipeline problem.
