# Research: sources/newlib-cygwin/include/nlm/common.h

## Purpose

`nlm/common.h` defines constants and preprocessor machinery shared by internal and external BFD support for NetWare Loadable Modules. It provides target-size selection, token-pasting helpers for 32-bit and 64-bit names, common string/field limits, default stack size, and Alpha relocation constants used by NLM conversion.

## Important APIs/Data Structures

The key configuration macro is `NLM_ARCH_SIZE`, defaulting to 32. It selects `NLM_TARGET_LONG_SIZE`, `NLM_TARGET_ADDRESS_SIZE`, `NLM_NAME`, and `NLM_HIBIT` for 32-bit or 64-bit forms. Token helpers include `NLM_CAT2`, `NLM_XCAT2`, `NLM_CAT4`, `NlmNAME`, and `nlmNAME`. Shared limits include `NLM_MAX_DESCRIPTION_LENGTH`, `NLM_MAX_SCREEN_NAME_LENGTH`, `NLM_MAX_THREAD_NAME_LENGTH`, `NLM_MAX_COPYRIGHT_MESSAGE_LENGTH`, `NLM_SIGNATURE_SIZE`, `NLM_HEADER_VERSION`, `NLM_MODULE_NAME_SIZE`, and `NLM_DEFAULT_STACKSIZE`. Alpha support includes `NLM32_ALPHA_MAGIC`, `ALPHA_R_*` relocation types, section indices, and `ALPHA_R_NW_RELOC_*` extension values.

## Control Flow

There is no runtime flow. Preprocessor flow selects 32-bit or 64-bit target sizes and generates type names used by `nlm/external.h`. The Alpha constants are consumed when relocation parsers or converters classify Alpha relocation records.

## Dependencies

The file assumes BFD scalar types such as `bfd_vma` are available when macros like `NLM_HIBIT` are expanded. It must be included before headers that rely on `NLM_TARGET_LONG_SIZE`, `NLM_TARGET_ADDRESS_SIZE`, or generated `NlmNAME`/`nlmNAME` identifiers.

## Integration Points

This is the common contract between NLM internal structures, external byte layouts, and architecture extension headers. It is also used by converter code that needs Alpha relocation numbers without including the full Alpha external header.

## Risks

Token-pasting behavior is carefully written to avoid invalid preprocessing tokens such as `32_`; simplifying it can break strict preprocessors. `NLM_ARCH_SIZE` values other than 32 or 64 leave key target-size macros undefined. Field-length constants encode file-format limits and must match reader/writer validation.

## Test/Build Signals

Build signals include successful preprocessing for both `NLM_ARCH_SIZE=32` and `NLM_ARCH_SIZE=64`, with generated names matching expected `Nlm32_*` or `Nlm64_*` forms. Runtime signals include enforcing field-length limits, using the correct high-bit mask, and mapping Alpha relocation constants consistently in NLM converters.
