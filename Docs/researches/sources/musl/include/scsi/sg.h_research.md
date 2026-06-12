# Research: sources/musl/include/scsi/sg.h

## Purpose
Defines Linux SCSI generic ioctl structures, flags, status values, and version/control constants. The file has 129 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `Sg_io_hdr`, `Sg_io_vec`, `Sg_scsi_id`, `Sg_req_info`, `sg_iovec_t`, `sg_io_hdr_t`, `sg_req_info_t`. Public records/enums include `sg_iovec`, `sg_io_hdr`, `sg_scsi_id`, `sg_req_info`, `sg_header`. Representative object-like macros/constants include `SG_DXFER_NONE`, `SG_DXFER_TO_DEV`, `SG_DXFER_FROM_DEV`, `SG_DXFER_TO_FROM_DEV`, `SG_FLAG_DIRECT_IO`, `SG_FLAG_LUN_INHIBIT`, `SG_FLAG_NO_DXFER`, `SG_INFO_OK_MASK`, `SG_INFO_OK`, `SG_INFO_CHECK`, `SG_INFO_DIRECT_IO_MASK`, `SG_INFO_INDIRECT_IO`, `SG_INFO_DIRECT_IO`, `SG_INFO_MIXED_IO`, `SG_EMULATED_HOST`, `SG_SET_TRANSFORM`, `SG_GET_TRANSFORM`, `SG_SET_RESERVED_SIZE`, `SG_GET_RESERVED_SIZE`, `SG_GET_SCSI_ID`, plus 8 more. Function-like macros include `SG_SCATTER_SZ`, `SG_DEFAULT_TIMEOUT`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header.

## Dependencies
No direct include dependencies are visible beyond compiler predefined macros and the file's include guard.

## Integration Points
Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/scsi/sg.h` under the default musl feature profile. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
