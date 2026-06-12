# Research: sources/valgrind/nightly/README.txt

## Purpose
Documents the `nightly/` automated Valgrind build-and-test system. It explains how a cron-style runner compares the current repository state with the state from 24 hours earlier, builds both trees, runs regression tests, and mails a concise old/new comparison.

## Important APIs/Data Structures
The file defines no code APIs, but it specifies the configuration contract consumed by `nightly/bin/nightly`: `ABT_DETAILS`, `ABT_CONFIGURE_OPTIONS`, `ABT_EVAL`, `ABT_RUN_REGTEST`, `ABT_JOBS`, `ABT_PERF`, `ABT_PERF_TOOLS`, and `ABT_PERF_REPS`. It also defines the `conf/$TAG.sendmail` interface: subject, body file, and diffs attachment file.

## Control Flow
Setup starts from a shallow clone, a machine tag, a sourced `conf/$TAG.conf`, and an executable `conf/$TAG.sendmail`. A run clones/checks out old and new trees, skips testing if no commits occurred, otherwise configures, builds, installs, runs regression tests, compares summaries, and sends mail.

## Dependencies
The documented system depends on Git, GNU coreutils, a shell compatible with the configuration syntax, Valgrind regression-test prerequisites, and a local mail mechanism such as `mail`, `mailx`, or `mutt`.

## Integration Points
It integrates with cron, `nightly/bin/nightly`, tag-specific `.conf` and `.sendmail` files, Valgrind's `make regtest`, optional performance testing, and generated run artifacts under `$DIR/nightly`.

## Risks
Risks include mailer misconfiguration, temporary Git server failure, nondeterministic tests, platform-specific regressions, and stale machine descriptions if `ABT_DETAILS` is hardcoded.

## Test/Build Signals
Expected signals are `old.short`, `new.short`, `diff.short`, `final`, `diffs.txt`, verbose logs, `sendmail.log`, and `unchanged.log` when no tests run.
