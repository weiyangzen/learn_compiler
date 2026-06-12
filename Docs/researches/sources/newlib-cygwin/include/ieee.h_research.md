# Research: sources/newlib-cygwin/include/ieee.h

## Purpose

`ieee.h` defines the BFD-facing data model for IEEE Standard 695-1980 Universal Format for Object Modules. It names record opcodes, basic module and address descriptors, section metadata, and base numbering constants used by object readers and writers for this legacy object format.

## Important APIs/Data Structures

`ieee_module_begin_type` stores processor and module names for module-begin records. `ieee_address_descriptor_type` records MAU bit width, MAUs per address, and byte order using `IEEE_LITTLE` or `IEEE_BIG`. `ieee_w_variable_type` overlays eight file offsets with named offsets for major file parts such as extension, environment, section, external, debug, data, trailer, and ME records. `ieee_record_enum_type` is the main opcode table, covering numeric encodings, module boundaries, variables, expression operators, section/address records, relocation/data records, debug records, weak references, repeat data, and block markers. `ieee_section_type` describes section index, type, name, parent/sibling links, and context.

## Control Flow

The header itself has no functions. A reader uses the byte stream's record values to dispatch through `ieee_record_enum_type`, populates module and address descriptors, records part offsets in the W-variable union, and builds section records using the section base constants. Writers perform the inverse mapping from internal section/symbol state to these record opcodes.

## Dependencies

The structures rely on BFD scalar types such as `bfd_vma` and `file_ptr`; consumers provide stream I/O, endian conversion, record-length decoding, symbol-table construction, and relocation handling. The record values are fixed external-format constants and must remain synchronized with IEEE-695 encodings.

## Integration Points

This header integrates with BFD's IEEE object backend as the shared vocabulary between parser code and object-construction code. It also connects section numbering, public symbol numbering, and reference numbering through `IEEE_SECTION_NUMBER_BASE`, `IEEE_PUBLIC_BASE`, and `IEEE_REFERENCE_BASE`.

## Risks

The enum mixes one-byte and extended two-byte record values, so parser dispatch must distinguish `0xe2` extension records from complete opcodes such as `0xe2d3`. The W-variable union exposes raw file offsets; stale or unchecked offsets can point to invalid object sections. The header does not define bounds or validation logic, so malformed object files must be rejected by consumers.

## Test/Build Signals

Useful build signals are successful compilation of the IEEE BFD backend with BFD typedefs in scope. Runtime signals include round-tripping byte order descriptors, recognizing module begin/end records, correctly interpreting extended `0xe2` and `0xf1` records, resolving section indices from the defined base, and rejecting truncated or unknown record streams without out-of-bounds reads.
