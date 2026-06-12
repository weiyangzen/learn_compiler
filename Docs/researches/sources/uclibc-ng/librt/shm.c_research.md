# Research: sources/uclibc-ng/librt/shm.c

## Purpose

`shm.c` implements POSIX shared-memory object names using filesystem paths under `/dev/shm` by default.

## Important APIs/Data Structures

Important APIs are `shm_open`, `shm_unlink`, and internal `get_shm_name`. Key constants are `_PATH_SHM` and `NAME_MAX`.

## Control Flow

`get_shm_name` strips leading slashes and builds a malloc-owned path. `shm_open` opens it with close-on-exec semantics and maps `EISDIR` to `EINVAL`. `shm_unlink` builds the same path, unlinks it, and preserves operation errno across freeing.

## Dependencies

It depends on file APIs `open`, `fcntl`, `unlink`, allocation/formatting functions, errno, and optional GNU `asprintf`.

## Integration Points

The file maps POSIX shared-memory namespace calls to the host filesystem and `librt` exported symbols.

## Risks

Risks include fixed `NAME_MAX` truncation in non-GNU builds, filesystem availability of `/dev/shm`, name normalization differences from POSIX, and close-on-exec fallback assumptions.

## Test/Build Signals

Tests should cover leading slash variants, overlong names, create/open/unlink behavior, close-on-exec flag presence, and EISDIR-to-EINVAL mapping.
