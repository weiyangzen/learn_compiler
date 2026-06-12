# Research: sources/newlib-cygwin/include/nlm/internal.h

## Purpose

`nlm/internal.h` declares BFD's in-memory representation of NetWare Loadable Module headers. It converts target external byte fields into host scalar fields for fixed, variable, version, copyright, extended, custom, and Cygnus extension headers.

## Important APIs/Data Structures

`Nlm_Internal_Fixed_Header` stores signature, version, module name, code/data/custom/dependency/relocation/external/public/debug offsets and counts, procedure offsets, module type, and flags. `Nlm_Internal_Variable_Header` stores description text, stack size, reserved value, old thread name, screen name, and thread name. Optional headers include `Nlm_Internal_Version_Header`, `Nlm_Internal_Copyright_Header`, `Nlm_Internal_Extended_Header`, `Nlm_Internal_Custom_Header`, and `Nlm_Internal_Cygnus_Ext_Header`. Macro aliases map the same internal layouts to `Nlm32_*` and `Nlm64_*` names.

## Control Flow

There is no code in the header, but it defines the parser's destination model. BFD reads target-specific external fixed headers, variable headers, and optional auxiliary headers, converts byte-array fields into these host fields, and then performs linking or inspection using this normalized representation. Writers convert the internal structures back to target external forms.

## Dependencies

The header depends on `nlm/common.h` constants and BFD types such as `file_ptr`, `bfd_size_type`, and `bfd_vma`. The disabled typedef block documents intended NLM scalar types but is not compiled.

## Integration Points

It is the bridge between architecture-specific external NLM headers and generic BFD NLM logic. The Cygnus extension header integrates debug-information location data stored externally as a custom header with stamp `CyGnUsEx`.

## Risks

Internal fields are host-sized scalars, so conversions from 32-bit or 64-bit external fields must check overflow on narrow hosts. Variable text fields have fixed maximum lengths and require null termination. Custom headers store an untyped `void *hdr`, so ownership and lifetime must be managed by parser/writer code.

## Test/Build Signals

Build signals include successful compilation with BFD scalar types and common NLM constants in scope. Runtime signals include lossless external-to-internal-to-external conversion, correct optional-header recognition, field-length enforcement for description/screen/thread/copyright strings, and preservation of custom/Cygnus extension data.
