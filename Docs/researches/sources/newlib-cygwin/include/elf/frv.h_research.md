# Research: sources/newlib-cygwin/include/elf/frv.h

## Purpose
Defines FRV target-specific ELF relocation numbers and e_flags feature bits for BFD.

## Important APIs/Data Structures
Relocation declarations are generated with `reloc-macros.h` as `elf_frv_reloc_type`, ending at `R_FRV_max`. The header names 43 real relocation values; representative entries are `R_FRV_NONE`, `R_FRV_32`, `R_FRV_LABEL16`, `R_FRV_LABEL24`, `R_FRV_LO16`, `R_FRV_HI16`, `R_FRV_GPREL12`, `R_FRV_GPRELU12`, `R_FRV_GPREL32`, `R_FRV_GPRELHI`, `R_FRV_GPRELLO`, `R_FRV_GOT12`, and 31 more. Macro groups include EF constants: `EF_FRV_GPR_MASK`, `EF_FRV_GPR_32`, `EF_FRV_GPR_64`, `EF_FRV_FPR_MASK`, `EF_FRV_FPR_32`, `EF_FRV_FPR_64`, `EF_FRV_FPR_NONE`, `EF_FRV_DWORD_MASK`, and 24 more.

## Control Flow
There is no executable control flow; this header is declarative. Its practical control path happens when assembler, linker, BFD, or readelf code switches on relocation numbers, tests e_flags/section flags, or expands the relocation macro list.

## Dependencies
Includes `elf/reloc-macros.h` and relies on common ELF/BFD constants supplied by the including build.

## Integration Points
Integrated by the target BFD back end, assembler, linker, objdump/readelf relocation-name logic, and any loader-facing code that interprets the target-specific ELF flags or dynamic/section tags.

## Risks
The primary risk is numeric ABI drift: relocation values, e_flags bits, section flags, and sentinel constants must not be renumbered because object files and diagnostic tools depend on stable encodings. Consumers must also avoid assuming that the max sentinel is a valid relocation.

## Test/Build Signals
Build signals include successful preprocessing/compilation of the corresponding BFD target and readelf relocation-name generation. Useful behavioral checks are assembling small target objects, dumping relocations and ELF headers with readelf/objdump, and linking cases that exercise representative absolute, PC-relative, GOT/PLT, TLS, relaxation, or machine-flag paths present in this header.
