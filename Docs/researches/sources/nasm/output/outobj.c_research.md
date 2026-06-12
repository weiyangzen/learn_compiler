# Research: sources/nasm/output/outobj.c

## Purpose
`outobj.c` implements NASM Intel/Microsoft OMF `.obj` output, including the `obj` and `obj2` formats. It converts NASM segments, groups, publics, externals, data records, fixups, imports/exports, dependencies, and Borland debug records into OMF records.

## Important APIs/Data Structures
Exported descriptors are `of_obj` and `of_obj2`. The low-level writer centers on `ObjRecord` plus helpers such as `obj_new()`, `obj_clear()`, `obj_commit()`, `obj_emit()`, `obj_byte()`, `obj_word()`, `obj_dword()`, `obj_index()`, `obj_name()`, and `obj_fwrite()`. High-level state uses `Segment`, `Group`, `Public`, `External`, `ExtBack`, `ImpDef`, `ExpDef`, `FileName`, `LineNumber`, and `Array`. Important callbacks include `obj_init()`, `obj_out()`, `obj_deflabel()`, `obj_segment()`, `obj_directive()`, `obj_sectalign()`, `obj_segbase()`, `obj_write_file()`, and the Borland debug callbacks.

## Control Flow
The record layer builds size-limited OMF records and automatically continues records at committed breakpoints. Initialization reserves the first segment, resets all lists, and for `obj2` predefines Unix-section aliases to 32-bit OMF segments. Labels are classified as segment/group name feedback, public definitions, far-absolute publics, externals, commons, or the `..start` entry point. Output creates LEDATA and FIXUPP/FIXU32 records for raw bytes, reservations, absolute addresses, relative addresses, segment references, groups, default-WRT externs, and common references. Final writing emits THEADR, translator/dependency/import/export comments, LNAMES, SEGDEF, GRPDEF, EXTDEF/COMDEF, PUBDEF, LEDATA/FIXUP records, debug records, and MODEND/MODE32.

## Dependencies
The backend depends on NASM output, scanner/evaluator helpers for directive parsing, diagnostics, official comments/signature data, dependency lists, memory helpers, and `outlib.h` for legacy output unpacking and null callbacks. It also relies on `obj_stdmac` macros and Borland debug callback integration.

## Integration Points
`of_obj` targets MS-DOS/OS2/Win16-style OMF and `of_obj2` targets i386 OS/2 with predefined section aliases. Directives handle segment/group attributes, `uppercase`, `import`, `export`, and nodepend pragmas. `obj_segbase()` lets the assembler resolve grouped segments, absolute segments, and extern default-WRT bases. Borland debug callbacks collect line numbers, locals, and type values for records emitted by the same writer.

## Risks
OMF record continuation is delicate: callers must commit only at legal split points. Segment/group/default-WRT resolution depends on pass order and external back-reference blocks. Alignment is mapped into OMF-supported buckets, so unsupported or oversized requests are reduced or ignored. The file supports many historical linker quirks, making apparently small changes risky for old OMF consumers.

## Test/Build Signals
Build coverage requires `OF_OBJ` and/or `OF_OBJ2`. Runtime signals include valid `.obj` output under `-f obj` and `-f obj2`, `omfdump`-readable records, correct public/external/common records, correct FIXUPP/FIXU32 relocation encoding, proper import/export comments, dependency comments unless disabled, correct group handling such as `FLAT`, and Borland debug line/type records when `-gborland` is used.
