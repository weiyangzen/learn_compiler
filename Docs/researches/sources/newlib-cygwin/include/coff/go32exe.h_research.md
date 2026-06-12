# Research: sources/newlib-cygwin/include/coff/go32exe.h

## Purpose
`coff/go32exe.h` defines a COFF file header variant for DOS/go32 executables that prepend a loader stub before the standard COFF header.

## Important APIs/Data Structures
The core structure is `external_filehdr_go32_exe`, which starts with `stub[GO32_STUBSIZE]` and then repeats the standard COFF file header fields. The file redefines `FILHDR` and `FILHSZ` to point at this wrapper structure and size.

## Control Flow
Consumers include or configure a context where `GO32_STUBSIZE` is known, then this header shifts the file-header interpretation by the stub length. Readers and writers treat the executable stub plus COFF header as the file header region.

## Dependencies
The header depends on `GO32_STUBSIZE`, defined in `coff/internal.h` in this file set. It assumes the standard COFF header field layout after the stub.

## Integration Points
GO32/DJGPP executable support uses this header when producing or reading DOS-hosted COFF images with a loader stub. It integrates with generic COFF logic through the `FILHDR` and `FILHSZ` macro overrides.

## Risks
If `GO32_STUBSIZE` is not defined before inclusion, the structure and size macro are invalid. Any code assuming `FILHSZ == 20` will misread go32 executables. Stub contents are opaque here and must be managed elsewhere.

## Test/Build Signals
Tests should verify `FILHSZ` equals `GO32_STUBSIZE + 20`, parse a go32 executable with the COFF header after the stub, and ensure symbol and section offsets are interpreted relative to the full file layout.
