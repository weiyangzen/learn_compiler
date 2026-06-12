# Research: sources/rust/src/tools/rustfmt/tests/source/cfg_if/detect/os/linux/cpuinfo.rs

## Purpose
Linux runtime detection fixture that parses /proc/cpuinfo-style text for architecture feature flags and keeps cfg-heavy parser code stable under rustfmt.

## Important APIs/Data Structures
Declared Rust items: `struct CpuInfo`, `impl CpuInfo`, `fn new`, `fn field`, `fn raw`, `fn from_str`, `struct CpuInfoField`, `fn eq`, `fn exists`, `fn has`, `mod tests`, `fn raw_dump`, `const CORE_DUO_T6500`, `fn core_duo_t6500`, `const ARM_CORTEX_A53`, `fn arm_cortex_a53`, plus 6 more. Conditional forms present: `#![cfg_attr(not(target_arch = "arm"), allow(dead_code))]`, `#[cfg(test)]`. Fixture metrics: 301 lines, 8 comment/doc lines, 27 macro-call occurrences detected.

## Control Flow
The parser reads cpuinfo bytes/lines, matches architecture-specific feature names, accumulates capability flags, and test helpers feed representative cpuinfo fragments through the same parsing path.

## Dependencies
use imports: `self::std::{prelude::v1::*, fs::File, io, io::Read}`, `super::*`; extern crates: `std`; macro calls: `assert`, `assert_eq`; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `cfg_if/detect/os/linux/cpuinfo.rs`. The file mirrors cfg_if/std_detect-style module boundaries and integrates through cfg-selected OS/architecture detection modules.

## Risks
cfg-gated branches can silently diverge across targets, so formatting changes must preserve attributes and fallback behavior; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration. Contains in-file test functions: `raw_dump`, `core_duo_t6500`, `arm_cortex_a53`, `arm_cortex_a57`, `power8_powerkvm`, `power5p`.
