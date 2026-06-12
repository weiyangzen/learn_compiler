# Research: sources/rustfmt/tests/source/cfg_if/detect/os/linux/powerpc.rs

## Purpose

This file is the Linux PowerPC feature-detection shard in the `cfg_if` test tree. It models production-like CPU feature detection while giving rustfmt nested cfg, unsafe, and parser code to preserve.

## Important APIs and Data Structures

PowerPC feature constants, HWCAP/HWCAP2 masks, and detection functions. Visible Rust surfaces include functions: `check_for`, `detect_features`; imports: `crate::detect::{Feature, cache}`, `super::{auxvec, cpuinfo}`; attributes: `inline`.

## Control Flow

Masks linux capability words and converts them into runtime feature answers. Compile-time cfgs decide which branches exist before runtime detection runs.

## Dependencies

The file depends on auxvec.rs, Linux HWCAP definitions, PowerPC cfgs, and the parent detection API.

## Integration Points

It integrates as selected by the Linux module for PowerPC-family targets. Within this repository it is formatted as part of the cfg_if fixture subtree.

## Risks

Key risks are confusing HWCAP and HWCAP2 sources or formatting long cfg/bitmask expressions incorrectly.

## Test and Build Signals

Signals include successful rustfmt source-to-target comparison for this fixture and, in the upstream-style context, target-specific detection tests behind the relevant cfg/features.
