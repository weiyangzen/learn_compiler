# Research: sources/yasm/frontends/vsyasm/vsyasm.c

## Purpose
`vsyasm.c` implements `vsyasm`, a Visual Studio oriented Yasm frontend that accepts multiple input files and writes object/list/map outputs into configurable directories. It reuses the standard Yasm option parser but adjusts defaults and diagnostics for MSVC-style workflows.

## Important APIs/Data Structures
Important state includes output directories/extensions (`objdir_pathname`, `listdir_pathname`, `mapdir_pathname`, `objext`, `listext`, `mapext`), global symbol prefix/suffix, module pointers, `force_strict`, `warning_error`, `error_filename`, and `ewmsg_style`. `input_files` and `preproc_options` are `STAILQ` queues of `constcharparam`. The `options[]` table mostly mirrors `yasm.c` but uses directory/extension options.

## Control Flow
`main` initializes libyasm, modules, and queues; parses command-line options; handles help/version/license/listing; opens error output; defaults object format to `win32`, architecture to `x86`, parser to `nasm`, preprocessor to parser default, and debug format to `null`; validates input file queue; prepares output directories/extensions; then iterates each input file and calls `do_assemble`. `do_assemble` derives per-input filenames, creates architecture/object/preprocessor, applies prefix/suffix and saved preprocessing options, handles x86 `mode_bits` and `force_strict`, optionally injects a NASM `map` directive, parses/finalizes/optimizes/generates debug info, writes object/list files, outputs diagnostics, and frees per-file resources.

## Dependencies
It depends on libyasm, shared `frontends/yasm/yasm-options.h`, optional plugin loader, generated `license.c`, `compat-queue.h`, `bitvect.h`, and path helpers such as `yasm__splitpath`, `yasm__combpath`, and `yasm__createpath`.

## Integration Points
This frontend is built from `frontends/vsyasm` but reuses `frontends/yasm/yasm-options.c`. It integrates with object-format map directives, list format modules, Visual Studio diagnostic style (`-X vc`), and standard module loading.

## Risks
`cur_objfmt_module` is mutated after each object creation; because `vsyasm` processes multiple files, object-format side effects must not leak unexpectedly. Directory creation logic appends slashes in-place based on return offsets from `yasm__createpath`. Per-file failure exits the full batch on the first error. Saved preprocessor options intentionally persist across files, so handlers must avoid storing per-file state there.

## Test/Build Signals
Tests should build `vsyasm`, run `vsyasm --help`, assemble multiple files in one invocation, validate `-o`, `-l`, `--mapdir`, `--objext`, `--listext`, `--mapext`, `-X vc`, prefix/suffix options, and verify output directories are created. Error-file output should include the command line as its first line.
