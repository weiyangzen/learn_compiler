# Research: sources/uclibc-ng/include/scsi/scsi.h

## Purpose

`scsi.h` provides user-space constants for SCSI command opcodes, status/sense values, device types, message codes, mode select headers, and legacy SCSI ioctl numbers.

## Important APIs and Data Structures

The file defines many opcode macros such as `TEST_UNIT_READY`, `INQUIRY`, `READ_10`, `and WRITE_10; status values like GOOD and CHECK_CONDITION; sense keys; device types; struct ccs_modesel_head; message codes; and ioctl numbers including SCSI_IOCTL_GET_IDLUN and SCSI_IOCTL_PROBE_HOST`.

## Control Flow

There is no runtime control flow. Programs build command descriptor blocks and interpret status/sense fields using these constants, then pass commands through SCSI generic or ioctl interfaces.

## Dependencies

It depends on `<features.h>` only for libc feature scaffolding.

## Integration Points

Integration points include SCSI utilities, CD/tape/disk tools, sg driver consumers, and compatibility code expecting Linux SCSI user headers.

## Risks

Risks are stale constants versus newer SCSI standards, legacy ioctl behavior, and ABI expectations for structures shared with kernel drivers.

## Test and Build Signals

Signals include compiling SCSI command tools and smoke-testing ioctl/sg interactions on targets with suitable devices or mock drivers.
