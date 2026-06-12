# Research: sources/musl/include/scsi/scsi.h

## Purpose
Defines SCSI command opcodes, status values, sense keys, device types, and compatibility structures. The file has 150 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `ccs_modesel_head`. Representative object-like macros/constants include `TEST_UNIT_READY`, `REZERO_UNIT`, `REQUEST_SENSE`, `FORMAT_UNIT`, `READ_BLOCK_LIMITS`, `REASSIGN_BLOCKS`, `READ_6`, `WRITE_6`, `SEEK_6`, `READ_REVERSE`, `WRITE_FILEMARKS`, `SPACE`, `INQUIRY`, `RECOVER_BUFFERED_DATA`, `MODE_SELECT`, `RESERVE`, `RELEASE`, `COPY`, `ERASE`, `MODE_SENSE`, plus 8 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header.

## Dependencies
No direct include dependencies are visible beyond compiler predefined macros and the file's include guard.

## Integration Points
Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/scsi/scsi.h` under the default musl feature profile. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
