# Research: sources/rust/tests/ui/repr/16-bit-repr-c-enum.rs

## Purpose
This positive/auxiliary UI test covers representation attribute checking for `16 bit repr c enum`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Foo`, fn `size_of`, const/static `fn`, const/static `EXPECTED`, const/static `ACTUAL`, enum `foo`, const/static `_`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 50 physical lines, 46 nonblank lines, 9 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![feature(no_core, intrinsics, staged_api, rustc_attrs)]`; `#![no_core]`; `#![crate_type = "lib"]`; `#![stable(feature = "intrinsics_for_test", since = "3.3.3")]`; `#![allow(dead_code)]`; `extern crate minicore;`.

## Control Flow
A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate minicore`, `use minicore::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/16-bit-repr-c-enum.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ add-minicore; @ build-pass; @ revisions: avr msp430; @ [avr] needs-llvm-components: avr; @ [avr] compile-flags: --target=avr-none -C target-cpu=atmega328p --crate-type=rlib; @ [msp430] needs-llvm-components: msp430; @ [msp430] compile-flags: --target=msp430-none-elf --crate-type=rlib; @ ignore-backends: gcc. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
