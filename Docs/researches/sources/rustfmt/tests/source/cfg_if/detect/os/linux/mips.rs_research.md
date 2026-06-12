# Research: sources/rustfmt/tests/source/cfg_if/detect/os/linux/mips.rs

## Purpose

This file is the Linux MIPS feature-detection shard in the `cfg_if` test tree. It models production-like CPU feature detection while giving rustfmt nested cfg, unsafe, and parser code to preserve.

## Important APIs and Data Structures

MIPS feature constants and functions that map HWCAP or cpuinfo data to feature booleans. Visible Rust surfaces include functions: `check_for`, `detect_features`; imports: `crate::detect::{Feature, cache, bit}`, `super::auxvec`; attributes: `inline`.

## Control Flow

Accepts linux runtime data, checks known mips capability flags, and reports feature state through the parent detector api. Compile-time cfgs decide which branches exist before runtime detection runs.

## Dependencies

The file depends on linux auxvec/cpuinfo helpers, target_arch cfgs, and MIPS feature names.

## Integration Points

It integrates as target-specific child of detect/os/linux and rustfmt coverage for bitmask expressions. Within this repository it is formatted as part of the cfg_if fixture subtree.

## Risks

Key risks are MIPS auxvec inconsistencies under emulation and wrong bit constants.

## Test and Build Signals

Signals include successful rustfmt source-to-target comparison for this fixture and, in the upstream-style context, target-specific detection tests behind the relevant cfg/features.
