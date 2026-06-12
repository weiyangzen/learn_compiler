# Research: sources/newlib-cygwin/libgloss/m68k/m68k-semi.txt

## Purpose

Documents the m68k semihosting protocol implemented by hosted runtime files.

## Important APIs and Data Structures

Specifies the trigger sequences (`halt` on ColdFire, `bkpt #0` on other m68k), aligned `nop`, sentinel instruction `0x4e7bf000`, register use (`d0`, `d1`), parameter block layout, and request codes `HOSTED_EXIT` through `HOSTED_SYSTEM`.

## Control Flow

The protocol flow is: runtime places request code in `d0`, puts an immediate value or parameter-block pointer in `d1`, executes the recognized trigger sequence, the debug agent services the request and skips the sentinel, then results are read from the parameter block.

## Dependencies

Depends on debugger/simulator support and consistency with `io.h`, `cf-hosted.S`, `fido-hosted.S`, and `cf-crt0.S`.

## Integration Points

Serves as the human-readable integration contract for GDB remote File-I/O and simulator initialization across the m68k hosted library.

## Risks

Documentation drift from `io.h` request numbers or assembly trigger sequences would break host/runtime compatibility. The debug agent must adjust the PC correctly.

## Test and Build Signals

Signals include all `HOSTED_*` constants matching `io.h` and hosted I/O tests passing under a semihosting-aware debugger or simulator.
