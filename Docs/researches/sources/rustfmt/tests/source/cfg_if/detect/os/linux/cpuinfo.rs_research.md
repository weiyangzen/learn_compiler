# Research: sources/rustfmt/tests/source/cfg_if/detect/os/linux/cpuinfo.rs

## Purpose

This file is the Linux /proc/cpuinfo parser and fallback feature detector in the `cfg_if` test tree. It models production-like CPU feature detection while giving rustfmt nested cfg, unsafe, and parser code to preserve.

## Important APIs and Data Structures

line scanners, feature-name matching helpers, and architecture-specific feature queries. Visible Rust surfaces include functions: `new`, `field`, `raw`, `from_str`, `eq`, `exists`, `has`, `raw_dump`, and 5 more; structs: `CpuInfo`, `CpuInfoField`; modules: `tests`; constants: `CORE_DUO_T6500`, `ARM_CORTEX_A53`, `ARM_CORTEX_A57`, `POWER8E_POWERKVM`, `POWER5P`; macros: `assert!`, `assert_eq!`; imports: `self::std::{prelude::v1::*, fs::File, io, io::Read}`, `super::*`; attributes: `cfg(test)`, `derive(Debug)`, `test`.

## Control Flow

Reads or receives cpuinfo text, scans feature fields, tokenizes flags, and answers feature availability when auxvec is insufficient. Compile-time cfgs decide which branches exist before runtime detection runs.

## Dependencies

The file depends on Linux procfs text format, crate-local I/O gates, architecture cfgs, and sibling detector modules.

## Integration Points

It integrates as fallback path for Linux runtime CPU feature detection and formatter coverage for parser-like cfg-heavy code. Within this repository it is formatted as part of the cfg_if fixture subtree.

## Risks

Key risks are kernel format variation, token matching false negatives, and misplaced cfg-gated parser branches.

## Test and Build Signals

Signals include successful rustfmt source-to-target comparison for this fixture and, in the upstream-style context, target-specific detection tests behind the relevant cfg/features.
