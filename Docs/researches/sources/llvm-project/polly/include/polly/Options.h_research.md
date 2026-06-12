# Research: sources/llvm-project/polly/include/polly/Options.h

## Purpose

`Options.h` declares Polly's LLVM command-line option category. It provides a shared category object for grouping Polly options in LLVM's command-line help.

## Important APIs and Data Structures

- `extern llvm::cl::OptionCategory PollyCategory` is the single exported symbol.

## Control Flow

This header has no runtime control flow. Other source files include it when defining `llvm::cl` options so those options appear under the Polly category.

## Dependencies

It includes `llvm/Support/CommandLine.h`, which provides `llvm::cl::OptionCategory`.

## Integration Points

Many Polly option definitions can share this category, including detection, schedule optimization, dependence-analysis, and pass-pipeline options. It is also part of user-facing CLI/help behavior.

## Risks

The main risk is link-time: exactly one definition of `PollyCategory` must exist elsewhere. Any accidental duplicate definition or missing definition will fail the build. Category changes can affect option discoverability but not SCoP semantics.

## Test and Build Signals

Build/link success is the primary signal. CLI tests can inspect `--help` output to ensure Polly options are grouped under the intended category.
