# Research: sources/newlib-cygwin/winsup/utils/newgrp.c

## Purpose
`newgrp.c` implements the Cygwin `newgrp` command. It switches the process primary group, optionally constructs a login-style child environment, and execs the user's shell or a provided command.

## Important APIs/Data Structures
- `create_env_var` allocates `NAME=value` strings.
- `create_child_env` builds a POSIX environment from the Windows default user environment using `CreateEnvironmentBlock`, converts PATH to POSIX form, and adds `USER`, `LOGNAME`, `HOME`, `LANG`, and `TERM`.
- `main` resolves target group by name or numeric GID, verifies membership, calls `setgid`, and runs `execvpe`.

## Control Flow
The command accepts `-l` as the only supported option. It resolves the current passwd entry, selects the target group from the argument or the user's default GID, verifies the target group is in the supplementary group list, then calls `setgid`. If `-l` was supplied, it creates a stock environment and changes to the user's home directory. It finally execs either the user's shell or a command supplied after the group argument.

## Dependencies
The file depends on POSIX account/group APIs (`getpwuid`, `getgrnam`, `getgrgid`, `getgroups`, `setgid`, `execvpe`), Cygwin path-list conversion, and Win32/Userenv APIs for default environment creation.

## Integration Points
`newgrp` relies on Cygwin's implementation of `setgid`, which has Windows-specific behavior around primary group switching. It uses `/usr/bin` as a required PATH prefix for generated login environments.

## Risks
The environment builder has several early-return paths that can leak allocated Windows environment blocks or POSIX strings. The allocation calls use `sizeof(char *)` where byte counts were likely intended, which over-allocates on typical platforms but is semantically suspicious. Group switching is intentionally restricted to groups already in the supplementary list.

## Test/Build Signals
Source-visible build signals are the POSIX account/group, Cygwin, Windows, and Userenv includes. Runtime tests include `newgrp`, `newgrp GROUP`, `newgrp GID`, `newgrp -l GROUP`, invalid group handling, and attempting a group not in the supplementary list.
