# Research: sources/ninja/src/debug_flags.cc

## Purpose

`debug_flags.cc` defines global runtime flags used by Ninja diagnostics and selected cleanup/dependency behaviors.

## Important APIs and Data Structures

- Global variables: `g_explaining`, `g_keep_depfile`, `g_keep_rsp`, and `g_experimental_statcache`.
- Defaults are `false` for explaining and keeping auxiliary files, and `true` for experimental stat cache.

## Control Flow

There is no executable control flow in this file. It provides storage definitions for globals declared in `debug_flags.h`, allowing other translation units to read and mutate process-wide debug flags.

## Dependencies

The file includes standard containers and `graph.h`, although the current definitions only require the global symbols. Those includes likely reflect historical or nearby debug code needs.

## Integration Points

Command-line option parsing and build diagnostics can toggle these flags. Other modules consult them to decide whether to emit explanations, retain depfiles or rspfiles, or use stat-cache behavior.

## Risks

These process-wide globals are mutable shared state and are not namespaced by build invocation object. Defaults are user-visible, especially `g_experimental_statcache = true`. Unused includes can hide unnecessary coupling but do not affect behavior.

## Test and Build Signals

Build linkage is the primary signal: there must be exactly one definition of each extern from `debug_flags.h`. Runtime tests that exercise explain mode or keep-depfile/keep-rsp behavior indirectly validate these defaults and mutations.
