# Research: sources/newlib-cygwin/include/simple-object.h

## Purpose
Declares a minimal object-file reader/writer abstraction used by GCC without depending on the full BFD API. It supports discovering sections, reading object attributes, merging attributes, and creating object files with sections.

## Important APIs/Data Structures
Opaque handles are `simple_object_read`, `simple_object_attributes`, `simple_object_write`, and `simple_object_write_section`. APIs include `simple_object_start_read`, section find/iterate routines, attribute fetch/merge/release, write creation, section creation, data append, file output, and release functions.

## Control Flow
A caller opens a descriptor, starts a read handle, finds sections or attributes, releases it, starts a writer from compatible attributes, creates sections, adds data, writes to a descriptor, then releases the writer.

## Dependencies
Includes `stddef.h`, `sys/types.h`, and optionally `unistd.h`. File descriptors stay owned by the caller and must remain valid for active read/write handles.

## Integration Points
Used by compiler support code that emits or inspects small object files, especially for LTO and offload metadata where BFD would be too heavy.

## Risks
It cannot create an object completely from scratch; writer creation depends on attributes from an existing object. `COPY == 0` data must outlive the writer. Error reporting splits string messages and errno values.

## Test/Build Signals
Tests should cover ELF, Mach-O segment-name handling, section iteration, missing section behavior, attribute merge failures, copied versus borrowed data, and descriptor lifetime.
