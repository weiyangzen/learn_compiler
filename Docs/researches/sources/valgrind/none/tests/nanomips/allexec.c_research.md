# Research: sources/valgrind/none/tests/nanomips/allexec.c

## Purpose

`allexec.c` tests exec-family behavior in the nanoMIPS none-test area. In driver mode it forks children that execute `./allexec32` and `./allexec64` through multiple exec calls; in normal mode it prints the arguments it was execed with.

## Important APIs/Data Structures

- `extern char **environ` supplies the environment for `execve`.
- `S(...)` prints to stdout and flushes immediately, keeping parent/child output ordered enough for regression comparison.
- `FORKEXECWAIT(exec_call)` forks, executes the supplied call in the child, reports exec failure via `perror`, waits in the parent, and prints `child exited`.
- `test_allexec(char *exec)` runs `execlp` with no extra args, `execlp` with two constant args, and `execve` with an explicit minimal argv.

## Control Flow

If `main()` receives exactly one argument equal to `exec`, it prints that it will exec `./allexec32`, calls `test_allexec()` for that path, then repeats for `./allexec64`. Each forked child replaces itself with the selected executable unless exec fails.

For all other argument shapes, `main()` prints `program exec-ed:` followed by every argv element and exits zero. This is the mode observed by the execed child programs.

## Dependencies

- Headers: `<assert.h>`, `<stdio.h>`, `<string.h>`, `<sys/types.h>`, `<sys/wait.h>`, and `<unistd.h>`.
- Requires `fork`, `wait`, `execlp`, `execve`, and `perror`.
- Relies on prerequisite setup that creates `allexec32` and `allexec64` links or binaries in the working directory, as documented in the source comment.

## Integration Points

- Integrates with Valgrind's exec handling, especially architecture handoff in bi-arch setups.
- The source comment names `allexec_prepare_prereq` as the preparation step that creates the required links.
- The stdout transcript is the regression artifact: parent announcements, child argument prints, and `child exited` markers.

## Risks

- If prerequisite links are missing, children print exec failure diagnostics while the parent may still continue.
- `FORKEXECWAIT` does not call `_exit()` after a failed exec in the child, so a child can continue past the macro body if exec fails.
- Output ordering depends on flushes and process scheduling; the macro flushes stdout but stderr from failures is separate.
- `assert.h` is included but unused.

## Test/Build Signals

- Driver-mode run with argument `exec` should mention both `./allexec32` and `./allexec64`, show execed argv forms, and print `child exited` after each child.
- Failure signal is `exec failed` or fork/wait perror output.
- Build signal is normal C compilation plus successful test prerequisite creation for the two executable names.
