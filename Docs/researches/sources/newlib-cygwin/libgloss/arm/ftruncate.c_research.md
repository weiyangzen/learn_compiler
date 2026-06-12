# Research: sources/newlib-cygwin/libgloss/arm/ftruncate.c

## Purpose
This file supplies a minimal ARM libgloss `ftruncate` stub for targets that do not implement file truncation.

## Important APIs/Data Structures
The only exported API is `int ftruncate(int file, off_t length)`. It uses `errno` and the `ENOSYS` error code from `<errno.h>`, and `off_t` from `<sys/types.h>`.

## Control Flow
The function ignores its file descriptor and length arguments, sets `errno` to `ENOSYS`, and returns `-1`.

## Dependencies
It depends only on standard newlib headers. There is no monitor, syscall, or linker-symbol dependency in this stub.

## Integration Points
This provides the POSIX-facing non-underscore symbol. Linux ARM syscall builds can provide a real wrapper elsewhere, while this stub is suitable for bare-metal configurations where truncation is unsupported.

## Risks
Programs expecting `ftruncate` to work will fail at runtime with `ENOSYS`. If this object is linked into an environment that actually has truncation support, it may mask the intended implementation depending on library order.

## Test/Build Signals
A link test should confirm `ftruncate` resolves. A runtime unit check can assert that it returns `-1` and sets `errno == ENOSYS`.
