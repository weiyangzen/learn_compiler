# Research: sources/newlib-cygwin/include/vms/eihi.h

## Purpose
Defines the Alpha VMS Extended Image Identification block.

## Important APIs/Data Structures
Constants declare major/minor IDs. `struct vms_eihi` stores version, link time, image name, image ident, linker ident, and image build ident fields.

## Control Flow
Image readers follow `vms_eihd.imgidoff` to this block, decode identification strings and link timestamp, then expose them as image metadata.

## Dependencies
Standalone external-format header.

## Integration Points
Used by object inspection tools, BFD metadata extraction, and diagnostics for VMS images.

## Risks
Fixed-size string fields may not be NUL-terminated. Link-time interpretation requires VMS timestamp decoding.

## Test/Build Signals
Tests should cover fixed-width string trimming, version validation, and link-time decoding from known images.
