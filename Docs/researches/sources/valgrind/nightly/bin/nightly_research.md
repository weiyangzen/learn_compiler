# Research: sources/valgrind/nightly/bin/nightly

## Purpose
Implements the nightly automation described by the README. It compares a recent Valgrind tree against an older commit from the last 24 hours, builds and tests both, summarizes result changes, optionally runs performance tests, and invokes a tag-specific mailer.

## Important APIs/Data Structures
The main helper is `runcmd logfile description command`, which writes short and verbose status, executes through `ABT_EVAL`, and returns the command exit status. Configuration variables include `ABT_JOBS`, `ABT_EVAL`, `ABT_RUN_REGTEST`, `ABT_CONFIGURE_OPTIONS`, `ABT_PERF`, `ABT_PERF_TOOLS`, and `ABT_PERF_REPS`.

## Control Flow
The script validates two arguments, selects `cp`/`make` variants for FreeBSD, cleans prior artifacts, sources `conf/$TAG.conf`, clones the Valgrind repository, checks for commits after "24 hours ago", and exits with `unchanged.log` if none exist. It loops over `old` and `new`, checks out either the oldest recent commit or `HEAD`, runs autogen/configure/build/check/install/regtest, extracts regression summaries or log tails, computes `diff.short`, builds `final`, gathers truncated test diffs, renames them to `diffs.txt`, and calls `conf/$TAG.sendmail`.

## Dependencies
Requires POSIX shell utilities, Git, `awk`, `grep`, `sed`, `tail`, `find`, `wc`, `head`, compiler/binutils probes, platform `make`, Valgrind build scripts, optional Perl performance tooling, and a tag-specific mail script.

## Integration Points
Integrates with `nightly/conf/$TAG.conf`, `nightly/conf/$TAG.sendmail`, sourceware Git, Valgrind's build system, `make regtest`, `perf/vg_perf`, and generated artifacts consumed by email recipients.

## Risks
The script depends on `uname -o`, which is not portable to every Unix. `ABT_EVAL` receives a single command string, so quoting and remote execution wrappers are delicate. The checkout uses `echo $commits | awk '{print $NF}'`, which collapses newlines and relies on Git ordering. A malformed sourced config can alter the shell environment broadly.

## Test/Build Signals
Build status appears in `old.short`, `new.short`, `old.verbose`, and `new.verbose`. Regression changes appear in `diff.short` and `final`; failures are collected in `diffs.txt`; mailer diagnostics go to `sendmail.log`; no-change runs emit `unchanged.log`.
