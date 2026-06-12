# Research: sources/rust/tests/ui/feature-gates/feature-gate-c_variadic_experimental_arch.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: VaListInner, VaList; traits: Trait; functions: test, trait_test; attributes: feature(no_core, lang_items, rustc_attrs, c_variadic), no_core, repr(transparent)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-c_variadic_experimental_arch.rs`; revision matrix riscv32e sparc avr m68k msp430

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
compile flags: --target riscv32e-unknown-none-elf, --target sparc-unknown-none-elf, --target avr-none -Ctarget-cpu=atmega328p, --target m68k-unknown-none-elf -Ctarget-cpu=M68020, and 1 more; target/test filters: //@ ignore-backends: gcc, //@[riscv32e] needs-llvm-components: riscv, //@[sparc] needs-llvm-components: sparc, //@[avr] needs-llvm-components: avr, //@[m68k] needs-llvm-components: m68k, and 1 more; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ add-minicore; //@ ignore-backends: gcc; //@ revisions: riscv32e sparc avr m68k msp430; //@[riscv32e] compile-flags: --target riscv32e-unknown-none-elf; //@[riscv32e] needs-llvm-components: riscv; //@[sparc] compile-flags: --target sparc-unknown-none-elf; //@[sparc] needs-llvm-components: sparc; //@[avr] compile-flags: --target avr-none -Ctarget-cpu=atmega328p; plus 5 more

Feature attributes under test or enabled for setup: no_core, lang_items, rustc_attrs, c_variadic

Representative diagnostic markers: //~^ ERROR C-variadic function definitions on this target are unstable
