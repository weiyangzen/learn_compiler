# Research: sources/pahole/rpm/SPECS/dwarves.spec

## Purpose
`dwarves.spec` is the RPM packaging recipe for the dwarves tool suite and its shared libraries. It defines source metadata, build requirements, package descriptions, CMake build/install steps, file manifests, library subpackages, devel headers, and release changelog.

## Important APIs/Data Structures
RPM macros define `%{libname}` as `libdwarves` and `%{libver}` as `1`. The spec emits the main `dwarves` package, `%{libname}%{libver}`, and `%{libname}%{libver}-devel`. Key sections are `%prep`, `%build`, `%install`, `%ldconfig_scriptlets`, `%files`, and `%changelog`.

## Control Flow
RPM builds unpack the source with `%setup -q`, configure with `%cmake -DCMAKE_BUILD_TYPE=Release .`, compile with `%cmake_build`, and install with `%cmake_install`. The main package owns CLI tools and runtime data, the library package owns versioned shared objects, and the devel package owns headers and unversioned shared-library links.

## Dependencies
Build requirements are `gcc`, `cmake >= 2.8.12`, `zlib-devel`, and `elfutils-devel >= 0.130`. Runtime requires the matching `libdwarves1` package. The recipe relies on RPM’s CMake and ldconfig helper macros.

## Integration Points
The file list explicitly packages binaries covered by this work item: `pahole`, `pdwtags`, `pfunct`, `pglobal`, `prefcnt`, `scncopy`, and `syscse`. It also installs headers such as `btf_encoder.h`, `dwarves.h`, `dwarves_emit.h`, `dwarves_reorganize.h`, `elfcreator.h`, `elf_symtab.h`, and `rbtree.h` for consumers.

## Risks
The source URL and project URL are historical HTTP endpoints. The `%files` section must stay aligned with CMake install output; adding/removing tools or headers without updating the spec breaks RPM builds. Changelog content indicates features requiring newer libbpf/elfutils behavior, but the explicit build requirements here are minimal.

## Test/Build Signals
RPM build success is the main signal: `%cmake_build`, `%cmake_install`, file manifest checks, and automatic dependency generation. There is no `%check` section in this spec, so tests are not run by the package recipe as listed.
