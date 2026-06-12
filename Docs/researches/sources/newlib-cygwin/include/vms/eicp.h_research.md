# Research: sources/newlib-cygwin/include/vms/eicp.h

## Purpose
Defines Alpha VMS Extended Image Change Protection entries.

## Important APIs/Data Structures
`struct vms_eicp` stores section base virtual address, byte size, and new protection value.

## Control Flow
Image activator fixup readers apply or describe protection changes by iterating EICP entries referenced from EIAF change-protection data.

## Dependencies
Standalone external-format header, with protection values typically interpreted using `vms/prt.h`.

## Integration Points
Used with image section descriptors and activator fixup data to model runtime memory protection changes.

## Risks
Protection changes are security-sensitive. Misdecoded base/size can alter the wrong section. The `newprt` value must be matched against valid VMS protection constants.

## Test/Build Signals
Tests should verify protection decoding, base/size alignment, and invalid/truncated entry handling.
