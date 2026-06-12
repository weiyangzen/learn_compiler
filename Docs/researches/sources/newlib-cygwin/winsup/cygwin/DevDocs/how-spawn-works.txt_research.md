# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-spawn-works.txt

## Purpose
This developer note summarizes how `spawn.cc` handles spawn, vfork, and exec behavior, with emphasis on `_P_OVERLAY` exec semantics.

## Important APIs/Data Structures
Named elements include `spawn_guts`, the mode parameter, `_P_OVERLAY`, `CreateProcess`-style child startup, `real_path.iscygexec()`, argv copying/translation, parent handles, child event signaling, and process reparenting.

## Control Flow
`spawn_guts` locates the program, determines whether it is an executable or script/interpreter case, builds the command line, guesses whether the child is a Cygwin binary, prepares argv accordingly, passes a parent handle, and starts the child. For `_P_OVERLAY`, the parent waits until a Cygwin child signals readiness, a non-Cygwin child exits, or the child exits. It then either reparents the child or acts as a stub for non-Cygwin processes before the overlaying process exits.

## Dependencies
The behavior depends on path resolution, interpreter detection, Cygwin-vs-Win32 executable detection, process handles/events, PID/process-group metadata, and the broader spawn/fork/exec implementation.

## Integration Points
The note connects process creation to argv preparation, child initialization, exec overlay behavior, parent/child PID chains, and compatibility stubs for non-Cygwin children.

## Risks
The file explicitly says the description is out of date. Overlay semantics are complex because Cygwin and non-Cygwin children need different parent-visible behavior. Incorrect Cygwin-binary detection can choose wrong argv or synchronization behavior.

## Test/Build Signals
Runtime signals include spawning native executables, scripts requiring interpreters, Cygwin executables, non-Cygwin executables, `_P_OVERLAY` exec, vfork/exec, and process group/PID behavior after exec.
