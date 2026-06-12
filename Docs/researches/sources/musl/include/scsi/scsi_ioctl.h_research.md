# Research: sources/musl/include/scsi/scsi_ioctl.h

## Purpose
Defines legacy SCSI ioctl command numbers and ID/lun helper structures. The file has 11 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Representative object-like macros/constants include `SCSI_IOCTL_SEND_COMMAND`, `SCSI_IOCTL_TEST_UNIT_READY`, `SCSI_IOCTL_BENCHMARK_COMMAND`, `SCSI_IOCTL_SYNC`, `SCSI_IOCTL_START_UNIT`, `SCSI_IOCTL_STOP_UNIT`, `SCSI_IOCTL_DOORLOCK`, `SCSI_IOCTL_DOORUNLOCK`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header.

## Dependencies
No direct include dependencies are visible beyond compiler predefined macros and the file's include guard.

## Integration Points
Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/scsi/scsi_ioctl.h` under the default musl feature profile.
