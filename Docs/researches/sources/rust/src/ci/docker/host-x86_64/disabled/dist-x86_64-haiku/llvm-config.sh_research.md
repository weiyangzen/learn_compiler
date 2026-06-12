# Research: sources/rust/src/ci/docker/host-x86_64/disabled/dist-x86_64-haiku/llvm-config.sh

## Purpose

This disabled wrapper emulates or forwards selected `llvm-config` queries for the historical Haiku image.

## Important APIs and Data Structures

Its interface is the `llvm-config.sh <option>` command. A shell `case` statement returns values for supported options such as compiler/linker flags, libraries, or version-like queries.

## Control Flow

When invoked, it pattern-matches the first argument and prints the configured response needed by build scripts, avoiding a full native `llvm-config` dependency in the disabled image.

## Dependencies

It depends on `/bin/sh`, hard-coded LLVM/Haiku paths, and callers only asking supported `llvm-config` options.

## Integration Points

The Haiku Docker/toolchain flow used this wrapper where Rust/bootstrap expected `llvm-config` behavior.

## Risks

Unsupported options or stale path values break builds in non-obvious ways. As disabled infrastructure, it may not match current LLVM query expectations.

## Test and Build Signals

Signals would be Rust bootstrap accepting the wrapper for all LLVM queries needed by the Haiku build.
