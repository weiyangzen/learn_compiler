# Research: sources/yasm/libyasm/tests/timesover-err.asm

## Purpose
Negative test for `times` overflow or negative residual padding after output grows past a target.

## Important APIs/Data Structures
Emits `times 512 db 0`, then attempts `times 01FEh-($-$$) db 0`.

## Control Flow
After 512 bytes are emitted, the target expression `0x1FE - current_section_offset` becomes negative, so the second repeat should fail.

## Dependencies
Depends on section-origin symbols, hex constants, repeat-count arithmetic, and diagnostics.

## Integration Points
Integrates `times` validation with bytecode offset tracking.

## Risks
Risk is unsigned wraparound turning a negative count into a very large emission.

## Test/Build Signals
Expected signal is assembler error for invalid repeat count.
