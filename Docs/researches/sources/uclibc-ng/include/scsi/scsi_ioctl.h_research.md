# Research: sources/uclibc-ng/include/scsi/scsi_ioctl.h

## Purpose

`scsi_ioctl.h` defines a small set of legacy SCSI ioctl command numbers for host/device control.

## Important APIs and Data Structures

The constants include `SCSI_IOCTL_SEND_COMMAND`, `SCSI_IOCTL_TEST_UNIT_READY`, `SCSI_IOCTL_BENCHMARK_COMMAND`, `SCSI_IOCTL_SYNC`, `SCSI_IOCTL_START_UNIT`, `SCSI_IOCTL_STOP_UNIT`, `SCSI_IOCTL_DOORLOCK`, `and SCSI_IOCTL_DOORUNLOCK`.

## Control Flow

The header contains only macros. Runtime behavior is in callers invoking `ioctl` on SCSI device file descriptors and in the kernel drivers interpreting these request numbers.

## Dependencies

It has no local includes and relies on consumers to include ioctl/device headers as needed.

## Integration Points

It integrates with older SCSI management programs and code split between `<scsi/scsi.h>`, `<scsi/scsi_ioctl.h>`, `and <scsi/sg.h>`.

## Risks

Risks include obsolete request numbers, kernel support differences, and incomplete type context because this header provides command numbers but not ioctl argument structures.

## Test and Build Signals

Signals are compile tests for legacy SCSI ioctl users and runtime checks on systems with SCSI devices or emulated block devices.
