# Research: sources/meson/mesonbuild/compilers/objc.py

## Purpose
This file defines Meson's Objective-C compiler abstractions and concrete GNU, Clang, and Apple Clang variants. Its main role is to reuse C-like compiler behavior while exposing Objective-C language identity and `c_std` option handling.

## Important APIs and Data Structures
`ObjCCompiler` inherits `CLikeCompiler` and `Compiler`, declares `language = 'objc'`, provides display and sanity-check source text, and maps its standard option to `c_std`. `GnuObjCCompiler` and `ClangObjCCompiler` combine the Objective-C base with GNU or Clang mixins and define warning levels. `AppleClangObjCCompiler` layers Apple-specific C standard behavior on top of `ClangObjCCompiler`.

## Control Flow
Base initialization explicitly initializes both parent classes. `get_options()` adds a `UserStdOption('c', ALL_STDS)` keyed as `c_std`. GNU and Clang variants initialize their respective compiler mixins, build warning argument tables, and implement `get_option_std_args()` by reading target-specific or option-store values and emitting `-std=<value>` unless the value is `none`.

## Dependencies
The module imports C standard definitions from `.c`, Meson option classes, C-like/GNU/Clang/Apple compiler mixins, and warning argument lists from the GNU mixin module.

## Integration Points
CoreData has special handling for Objective-C `c_std`, and this file's `form_compileropt_key()` supports that shared option model. Build targets use these classes when Objective-C is enabled and invoke sanity checks with a minimal `#import` program.

## Risks
Objective-C deliberately shares `c_std`; incorrect key evolution could cause Objective-C targets to miss project or target overrides. GNU and Clang retrieve option values through slightly different paths, so option-store behavior must remain consistent. Apple Clang behavior is inherited entirely from mixins, so changes in Apple standard support affect this class indirectly.

## Test and Build Signals
Sanity builds should compile the generated Objective-C source. Option tests should show `objc` standard selection emitted as `-std=` through `c_std`. Warning-level tests should distinguish GNU's expanded supported warning list from Clang's `-Weverything`.
