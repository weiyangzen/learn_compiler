# Research: sources/llvm-project/offload/plugins-nextgen/common/src/Utils/ELF.cpp

## Purpose
This file implements common ELF inspection helpers for nextgen offload plugins. It identifies ELF buffers, validates target machine and ABI metadata, and performs efficient named symbol lookup with GNU/SysV hash tables or symbol-table fallback.

## Important APIs/data structures
- `isELF` accepts LLVM ELF magic variants.
- `getTargetMachine` maps host preprocessor architecture macros to ELF `EM_*` constants.
- `checkMachineImpl` validates executable/shared-object ELF type, CUDA and AMDGPU ABI details, and requested `e_machine`.
- `getSymbolFromGnuHashTable` and `getSymbolFromSysVHashTable` implement hash-table symbol lookup with bounds validation.
- `getHashTableSymbol` and `getSymTableSymbol` adapt ELF sections to `ELFSymbolRef`.
- `getSymbolImpl` searches hash sections first and then `SHT_SYMTAB`.
- `getSymbolAddressImpl` computes a file-buffer pointer for a symbol's section-relative address.

## Control flow
`checkMachine` creates an ELF object file from a memory buffer without eager content initialization, selects 64-bit LE or BE handling, then validates through `checkMachineImpl`. Symbol lookup iterates sections looking for GNU or SysV hash tables; if found, it returns the result of the first hash table lookup. If no hash section is present, it scans the regular symbol table. Address lookup obtains the raw symbol, section, rejects `SHT_NOBITS`, computes file offset as `section offset - section address + symbol value`, checks bounds, and returns `base + offset`.

## Dependencies
The file uses LLVM binary magic, object-file parsing, ELF types/constants, `MemoryBufferRef`, and LLVM `Expected`/error helpers. It is target-independent but contains CUDA and AMDGPU-specific ELF ABI validation logic.

## Integration points
`GenericPluginTy::checkELFImage` relies on `checkMachine` for plugin compatibility filtering. `GlobalHandler.cpp` uses `getSymbol` and `getSymbolAddress` to find globals, kernel environments, profiling tables, and RPC markers inside loaded images.

## Risks
Only 64-bit ELF files are accepted. `getSymbolImpl` returns after the first hash section, so an existing but incomplete or malformed hash table can prevent fallback to later symbol tables. String comparisons use `StrTab.drop_front(st_name).data() == Name`, relying on null-terminated string table entries and `StringRef` pointer/string comparison semantics. ABI range checks must be updated when new CUDA SM or AMDGPU machine constants are introduced.

## Test/build signals
Tests should exercise CUDA ABI v1/v2 validation, AMDGPU OSABI/ABIVERSION/e_flags validation, non-executable ELF rejection, endian handling, invalid hash-table sizes, bad symbol indexes, missing symbols, hash-table hits, and symbol-table fallback. Runtime signals include successful image compatibility checks and global symbol resolution in real device images.
