# Research: sources/ninja/src/clean.cc

## Purpose

`clean.cc` implements Ninja's clean operations. It removes outputs, depfiles, rspfiles, and stale build-log outputs according to targets, rules, all graph edges, or dead log entries.

## Important APIs and Data Structures

- Public methods implemented for `Cleaner`: `CleanAll()`, `CleanDead()`, `CleanTarget()`, `CleanTargets()`, `CleanRule()`, and `CleanRules()`.
- Internal helpers: `RemoveFile()`, `FileExists()`, `Report()`, `Remove()`, `IsAlreadyRemoved()`, `RemoveEdgeFiles()`, `DoCleanTarget()`, `DoCleanRule()`, `Reset()`, `LoadDyndeps()`, `PrintHeader()`, and `PrintFooter()`.
- State fields include `state_`, `config_`, `dyndep_loader_`, `removed_`, `cleaned_`, `cleaned_files_count_`, `disk_interface_`, and `status_`.

## Control Flow

Each public clean entry point resets counters and visited sets, prints a header unless quiet, loads pending dyndep files, performs the requested traversal, then prints a footer and returns `status_`. `CleanAll()` iterates every non-phony edge, optionally skips generator rules, removes all outputs, and removes each edge's depfile/rspfile. `CleanTarget()` recursively walks input-producing edges from a target while using `cleaned_` to avoid revisiting nodes. `CleanRule()` scans all edges and removes outputs whose rule name matches. `CleanDead()` removes build-log entries that no longer map to a live output or input node in the current graph.

`Remove()` deduplicates paths through `removed_`. In dry-run mode it only reports existing files. In normal mode it delegates to `DiskInterface::RemoveFile()` and records failure status on hard errors.

## Dependencies

The implementation depends on `clean.h`, `disk_interface.h`, `graph.h`, `state.h`, and `util.h`. It relies on `Edge` bindings for `generator`, depfile, rspfile, dyndep, phony status, inputs, and outputs. It also relies on path canonicalization for command-line targets.

## Integration Points

`Cleaner` is used by clean tools and interacts with `State` graph ownership, `DyndepLoader`, `BuildLog::Entries`, `DiskInterface`, and build configuration verbosity/dry-run modes. Depfile and rspfile removal ties cleaner behavior to command evaluation through `Edge::GetUnescapedDepfile()` and `Edge::GetUnescapedRspfile()`.

## Risks

Cleaning is destructive outside dry-run mode, so rule filtering, phony detection, generator skipping, and path canonicalization must remain precise. `LoadDyndeps()` intentionally ignores dyndep load errors, which preserves best-effort cleanup but may leave undiscovered outputs behind. Recursive target cleaning can remove intermediate products reachable from a selected output, so traversal semantics are user-visible.

## Test and Build Signals

`clean_test.cc` covers clean-all, clean-target, clean-rule, dry-run, generator, depfile, rspfile, dyndep, missing dyndep, phony, failure, spaces in auxiliary file paths, and dead-log cleanup behavior. Build signals include successful compilation with graph, dyndep, disk-interface, and build-log types.
