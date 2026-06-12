# Research: sources/valgrind/none/tests/amd64/bt_flags.c

## Purpose

`bt_flags.c` tests AMD64 `bt` flag behavior. It verifies that `bt` sets carry from the selected bit while preserving or leaving other tracked OSZAP flags according to hardware behavior across all combinations of initial condition-code bits.

## Important APIs and Data Structures

- Type aliases: `ULong` and `UInt`.
- Condition-code bit shifts and masks define overflow, sign, zero, auxiliary, carry, and parity bits.
- `CC_MASK_OSZACP` selects the subset of flags that the test reports.
- `showFlags()` formats tracked flags as a six-character `oszacp` string.
- `do_test(val, ix)` drives a complete flag-combination sweep for one source value and bit index.

## Control Flow

`do_test()` nests six loops to enumerate all 64 combinations of initial OSZACP flags. For each combination it constructs a small block containing initial flags, value, index, and output storage. Inline assembly loads the initial flags using `pushq`/`popfq`, loads `val` and `ix`, executes `bt %r13, %r14`, captures flags with `pushfq`/`popq`, and stores them back. The C code masks the output flags, formats before and after states, and prints one result line.

`main()` runs `do_test(0x8000, 14)` and `do_test(0x8000, 15)`, separated by a blank line. These cases should produce carry clear and carry set respectively.

## Dependencies

The file includes `<stdio.h>` and `<string.h>`. It depends on GNU C inline assembly, AMD64 general-purpose registers `%r13`, `%r14`, `%r15`, and the ability to manipulate flags with `pushfq`/`popfq`.

## Integration Points

This standalone regression source integrates through deterministic stdout. The comments note that only OSZACP flags are reported because Valgrind may differ from real hardware in unrelated flags, so the integration contract is intentionally limited to the condition-code subset relevant to `bt`.

## Risks

- Directly loading flags with `popfq` can be constrained by privilege or masked bits; the test avoids unrelated bits but still depends on user-mode flag behavior.
- The nested sweep produces many lines; formatting changes would affect expected output even if semantics are unchanged.
- `bt` has different memory-index behavior from register-index behavior, but this test covers only register source and register index.

## Test and Build Signals

Successful execution prints 128 deterministic flag-transition lines, with carry always clear for index 14 and set for index 15. Semantic failures appear as changed after-flag strings, especially unexpected changes to preserved OSZAP bits or incorrect carry state.
