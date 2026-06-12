# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_assert.c

## Purpose
Implements the UHI assert-reporting hook used by `uhi_assert` and related runtime diagnostics.

## Important APIs/Data Structures
Exports `__uhi_assert(const char *message, const char *filename, int32_t line_num)`. It uses UHI operation `__MIPS_UHI_ASSERT`, `$4` for message, `$5` for filename, `$6` for line, `$25` for operation, and `$2/$3` for syscall return registers.

## Control Flow
The function binds arguments to fixed MIPS registers, initializes `$2` with `__MIPS_UHI_SYSCALL_NUM`, executes `SYSCALL(__MIPS_UHI_SYSCALL_NUM)`, and returns without interpreting a result.

## Dependencies
Includes `<stdint.h>`, `<mips/hal.h>`, and `<mips/uhi_syscalls.h>`. Depends on `_MIPS_HAL_NOMIPS16` and UHI trap support.

## Integration Points
Declared by `hal.h` and used by the `uhi_assert` macro when `NDEBUG` is not defined.

## Risks
If the UHI host does not implement assert handling, the call may trap unexpectedly or return without reporting. The inline assembly register constraints are ABI-sensitive.

## Test/Build Signals
Compile under supported MIPS ABIs and run an assertion failure under a UHI-aware simulator to verify message, filename, and line are delivered.
