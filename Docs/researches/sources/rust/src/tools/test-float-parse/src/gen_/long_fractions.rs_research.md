# Research: sources/rust/src/tools/test-float-parse/src/gen_/long_fractions.rs

## Purpose

This generator creates repeated decimal fractions such as `0.111...` for every digit and many lengths. It stresses long fractional parsing and decimal-to-binary rounding behavior.

## Important APIs and Data Structures

Important data structures are `RepeatingDecimal`, `MAX_DIGIT`, `MAX_DECIMALS`, `PREFIX`, and the `String` buffer used to grow each decimal. The write context is an owned `String`.

## Control Flow

`new` starts at digit zero with `0.`. `next` pushes the current digit, clones the growing buffer, and when the decimal length limit is exceeded, resets to the next digit. `write_string` transfers the generated string into the runner buffer.

## Dependencies

Dependencies are standard `String` manipulation, `char::from_digit`, formatting traits, and the crate's `Generator` interface. The generic float type is used only for trait implementation consistency.

## Integration Points

It integrates with the main registration path as `repeating decimal` and provides deterministic long-fraction cases for all registered float types.

## Risks

Risks include the total count being easy to misread because the implementation includes an initial push and digit rollover behavior. Cloning strings is intentional here but can become costly if limits are raised.

## Test and Build Signals

Signals are runner warnings if executed counts diverge from `total_tests`, plus validation failures on long `0.dddd...` inputs.
