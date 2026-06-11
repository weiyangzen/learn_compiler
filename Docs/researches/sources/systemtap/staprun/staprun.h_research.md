# Research: sources/systemtap/staprun/staprun.h

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/staprun.h`
Purpose: common public header for `staprun` and `stapio`, collecting platform includes, logging/color macros, protocol includes, globals, and function declarations.

Important symbols/configuration:
- Logging macros: `err`, `warn`, `dbug`, `perr`, `_err`, `_perr`.
- Safe formatting helpers: `sprintf_chk`, `snprintf_chk`.
- Shared constants:
  - `MODULE_NAME_LEN`
  - `MAXMODOPTIONS`
  - `MAX_NR_CPUS`
  - filesystem magic values for debugfs/relayfs
- Includes transport ABI definitions from `../runtime/transport/transport_msgs.h`.
- Declares all major runtime entry points and shared globals.

Dependencies:
- Pulls in `../config.h`, `../privilege.h`, `stap-probe.h`, transport message definitions, libc/kernel headers.

Integration role:
- Central compile-time contract tying together loader, I/O runtime, monitor, relay, and shared utility code.
- Also defines user-visible message formatting behavior, including color control.

Risks:
- Very broad include surface; changes here can recompile and affect almost everything.
- `print_stderr` dynamically allocates formatting buffers for every message; safe but not cheap.
- Some macros rely on GNU C statement-expression extensions.

Study notes:
- This header is the best index of subsystem boundaries: control, relay, monitor, module insertion, start/attach, and protocol state are all declared here.
