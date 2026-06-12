# Research: sources/newlib-cygwin/libgloss/nios2/io-system.c

## Purpose
Implements hosted `_system` by forwarding command execution to the GDB File-I/O protocol.

## Important APIs/Data Structures
Exports `int _system(const char *command)`. Uses `HOSTED_SYSTEM`, command pointer/length parameters, errno conversion, and `WEXITSTATUS`.

## Control Flow
Hosted flow passes the command and length, or length 0 for null command, then traps. If a command was provided and the host returned a nonnegative exit code, it shifts the code until newlib's wait-status macros report the same exit status. Unhosted flow returns 0 for null command and `ENOSYS` for real commands.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled. It also depends on `<stdlib.h>`, `<string.h>`, and `<sys/wait.h>`.

## Integration Points
Connects C library `system()` behavior to the host shell or host command handler exposed by the debug agent.

## Risks
The wait-status encoding loop is unusual and could behave poorly for unexpected status encodings. Host command execution is a security and reproducibility boundary.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
