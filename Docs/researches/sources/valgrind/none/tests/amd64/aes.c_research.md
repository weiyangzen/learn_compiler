# Research: sources/valgrind/none/tests/amd64/aes.c

## Purpose
Tests Valgrind's implementation/translation of amd64 AES-NI instructions. It executes `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist` against known vectors and native-output-derived cases.

## Important APIs/Data Structures
Defines fixed-width aliases (`UInt`, `Int`, `UChar`, `ULong`, `Bool`) and union `V128` for 128-bit data. Helpers `fromhex`, `expand`, `tohex`, and `unexpand` convert between 32-character hex strings and byte vectors. Per-instruction wrappers execute inline assembly and optionally assert against expected results. `Aes_Args` holds two vector strings plus an immediate for key generation.

## Control Flow
`main` first runs documented AES examples with explicit expected outputs. It then iterates over `aes_args`, running the keygen, encrypt, decrypt, last-round, and inverse-mix-column wrappers without inline expected values, relying on expected stdout generated from native behavior.

## Dependencies
Depends on amd64 AES-NI instruction support, GCC-style inline assembly, `string.h`, `stdio.h`, and `assert.h`. The makefile includes this test when `BUILD_SSE42_TESTS` is true.

## Integration Points
Built by `amd64/Makefile.am` as `aes` and paired with `aes.vgtest` and `aes.stdout.exp`. It feeds Valgrind's instruction decoder and VEX translation validation.

## Risks
Running on hardware or emulators without AES-NI would fail unless configure skips the test. The wrappers adjust `%rsp` by 1024 bytes inside inline assembly, which is sensitive to compiler assumptions but used consistently. Expected-output cases without asserts rely on stdout comparison rather than internal validation.

## Test/Build Signals
Assertion failures abort the program. Passing runs print deterministic lines for each AES instruction invocation that match `aes.stdout.exp`.
