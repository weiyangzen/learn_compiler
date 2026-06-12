# Research: sources/valgrind/none/tests/ppc32/test_gx.c

## Purpose

`test_gx.c` tests PowerPC reciprocal estimate and reciprocal square-root estimate instructions. It covers `fre`, `fres`, `frsqrte`, and `frsqrtes` across a fixed set of special, negative, tiny, normal, and huge floating-point inputs.

The file comments call `fre` and `frsqrtes` "Marie Celeste" instructions because documentation and implementation support are inconsistent. For those two, the source emits raw instruction words rather than relying on assembler mnemonics.

## Important APIs/Data Structures

`do_fre`, `do_fres`, `do_frsqrte`, and `do_frsqrtes` are one-input wrappers using a two-element stack array. Each wrapper loads `block[0]` into `fr1`, executes one estimate instruction, stores `fr1` into `block[1]`, and returns it.

`do_fre` emits `.long 0xfc200830`, documented in the comment as `fre %f1,%f1`. `do_frsqrtes` emits `.long 0xec200834`, documented as `frsqrtes %f1,%f1`. `fres` and `frsqrte` use normal assembler mnemonics.

`do_one()` is the common output driver. `main()` allocates 19 `double` inputs using `tests/malloc.h`, runs all four wrappers through `do_one()`, then frees the array.

## Control Flow

`main()` builds the input corpus, including positive and negative infinity, NaN, signed NaN, negative magnitudes, tiny magnitudes, and positive magnitudes. It then prints four blocks in order: `fre`, `fres`, `frsqrte`, and `frsqrtes`.

Each block prints lines as `<instruction> <input> -> <result>`, with input formatted as `%e` and result formatted as `%4.1e`.

## Dependencies

The file includes `stdio.h` and `tests/malloc.h`. The Valgrind test-local malloc header is the only non-standard include among these small floating-point tests.

It depends on PowerPC inline assembly, `lfd`/`stfd`, the `fres` and `frsqrte` assembler mnemonics, and runtime support for the raw opcode encodings used for `fre` and `frsqrtes`.

## Integration Points

The test is a standalone stdout-producing none-test. It is aimed at Valgrind instruction decoding/execution support for reciprocal estimate instructions, especially opcodes that assemblers or CPUs may not uniformly advertise.

The raw `.long` opcodes are the key integration point with the decoder: they force the binary to contain the instruction encodings even if the assembler would reject the mnemonic.

## Risks

Runtime hardware may not implement `fre` or `frsqrtes`, as the comments warn. On unsupported hardware outside Valgrind emulation, these may raise illegal-instruction faults.

Approximate estimate instructions can have implementation-defined precision. The coarse `%4.1e` result format reduces output sensitivity, but differences may still appear across hardware or emulation implementations.

As with `test_fx.c`, the tiny dynamic allocation is unchecked.

## Test/Build Signals

Build success requires the assembler to accept `fres` and `frsqrte`; raw `.long` avoids mnemonic support requirements for `fre` and `frsqrtes`. A successful run emits four blocks with 19 lines each.

Important runtime signals are that the raw opcodes decode and execute under Valgrind and that special values such as infinities and NaNs produce stable formatted traces.
