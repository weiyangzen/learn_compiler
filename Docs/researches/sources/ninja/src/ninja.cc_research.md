# Research: sources/ninja/src/ninja.cc

## Purpose
Main executable entry point for Ninja. It parses command-line options, loads manifests and logs, dispatches subtools, rebuilds dirty manifests, configures jobserver/build status, and runs builds.

## Important APIs/Data Structures
- `Options`, `Tool`, and `NinjaMain`.
- `ReadFlags`, `ChooseTool`, `DebugEnable`, `WarningEnable`, `real_main`, and `main`.
- `NinjaMain` owns `State`, `RealDiskInterface`, `BuildLog`, `DepsLog`, build directory, and tool methods.

## Control Flow
Startup parses flags, optionally changes directory, handles early tools, then loops up to 100 times loading the manifest. Depending on tool timing it dispatches after load or logs. Normal builds ensure builddir/logs, try manifest regeneration, annotate previous elapsed times, collect targets, configure jobserver, and run `Builder`. Tool methods query graph state, print GraphViz, deps, missingdeps, targets, rules, commands, inputs, clean actions, and JSON compilation databases.

## Dependencies
This file integrates most listed modules plus build, clean, graph, logs, deps, disk, jobserver, JSON, manifest parser, metrics, missing deps, state, status, and utility code.

## Integration Points
It is the central integration point for CLI behavior, manifest parsing, status output, logs, jobserver client setup, and all `-t` tools.

## Risks
Many features share mutable `State` and log objects. Manifest rebuild loops can hide dirty-state bugs. Tool output formats are external contracts. Option parsing must preserve historical compatibility.

## Test/Build Signals
`ninja_test.cc` provides the unit-test main, while integration confidence comes from parser/status/missing-deps/json tests and manual CLI runs such as build, `-t query`, `-t compdb`, `-d stats`, and jobserver builds.
