# Research: sources/uclibc-ng/librt/spawn_int.h

## Purpose

`spawn_int.h` defines the internal file-action record format shared by POSIX spawn implementation files.

## Important APIs/Data Structures

Important data structures are `struct __spawn_action`, its tag enum (`spawn_do_close`, `spawn_do_dup2`, `spawn_do_open`), the tagged union for close/dup2/open parameters, and the helper prototype `__posix_spawn_file_actions_realloc`.

## Control Flow

There is no runtime flow in the header. Add-action functions fill records; `execute_file_actions` in `spawn.c` switches on the tag and performs the requested syscall in the child.

## Dependencies

It depends on `posix_spawn_file_actions_t` and types such as `mode_t` being visible from includers.

## Integration Points

This header is the private contract between file-action builders and the spawn executor.

## Risks

Changing record layout or tags requires updating every add-action file and the executor switch together. The open path pointer is borrowed, not owned.

## Test/Build Signals

Signals are successful compilation of all spawn files and spawn tests that combine close, dup2, and open actions in order.
