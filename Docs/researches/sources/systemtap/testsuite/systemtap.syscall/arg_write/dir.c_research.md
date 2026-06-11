# Research: sources/systemtap/testsuite/systemtap.syscall/arg_write/dir.c

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.syscall/arg_write/dir.c`
Specialized mutation test for pathname-argument capture on directory syscalls. Helper wrappers intentionally write `"STAPTEST"` into global buffer `s` and pass shifted pointers/adjusted args (`s-1`, `s+1`, `fd-1`, `mode-1`) so the traced syscall sees a valid final value even though the C call site argument literal is different. Integration role is verifying “argument-at-syscall-time” capture, not source-level parameters; risk is the intentionally tricky pointer arithmetic.
