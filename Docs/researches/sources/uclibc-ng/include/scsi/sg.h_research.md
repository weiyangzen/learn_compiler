# Research: sources/uclibc-ng/include/scsi/sg.h

## Purpose

`sg.h` exposes the Linux SCSI generic user-space ABI: request structures, transfer-direction flags, info/status bits, ioctl numbers, defaults, and the legacy `sg_header` interface.

## Important APIs and Data Structures

Important structures include `sg_iovec`, `sg_io_hdr`, `struct sg_scsi_id`, `sg_req_info`, `and struct sg_header. Constants cover SG_DXFER_*`, `direct-I/O flags`, `status/info masks`, `SG_IO`, `request-table and reset ioctls`, `timeout/queue/debug ioctls`, `defaults such as SG_SCATTER_SZ`, and backward-compatible typedef aliases.

## Control Flow

Consumers populate `sg_io_hdr` with CDB, sense, data, and timeout buffers, call `ioctl(fd, SG_IO, ...)`, then inspect status, host/driver status, residual count, duration, and info flags. Legacy consumers may use write/read with `sg_header`.

## Dependencies

It depends on `<features.h>` and the Linux sg driver ABI.

## Integration Points

Integration points are SCSI diagnostic tools, optical/tape utilities, block-device probes, and tests requiring generic SCSI command passthrough.

## Risks

Risks include kernel ABI drift, incorrect pointer/length ownership in `sg_io_hdr`, direct-I/O alignment assumptions, and legacy/modern interface confusion.

## Test and Build Signals

Signals include compiling sg clients, `sizeof` checks for ABI-sensitive structures, and SG_IO smoke tests against safe inquiry/test-unit-ready commands.
