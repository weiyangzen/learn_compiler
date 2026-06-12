# Research: sources/llvm-project/orc-rt/test/lit.cfg.py

## Purpose
Defines the lit configuration for ORC-RT shell-style regression tests.

## Important APIs and Data Structures
Important configuration fields are `config.name`, `lit.formats.ShTest()`, `test_source_root`, `test_exec_root`, `suffixes`, environment propagation for `PATH`, and LLVM default substitutions.

## Control Flow
When lit starts the ORC-RT suite, it loads this file, sets the source and execution roots, chooses shell-test semantics, filters by suffix, and installs standard substitutions/environment entries.

## Dependencies
Depends on lit, `llvm_config`, configured ORC-RT object-root variables, and the host environment path.

## Integration Points
It integrates `orc-rt/test` files such as `.test` scripts into LLVM's lit runner independently from GoogleTest unit binaries.

## Risks
Risks include incorrect execution root, missing suffixes for new test file types, or environment propagation differences that hide required tools.

## Test and Build Signals
Test/build signals are lit successfully loading the suite and discovering ORC-RT regression tests under `check-orc-rt`.
