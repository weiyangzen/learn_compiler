# Research: sources/valgrind/coregrind/pub_core_trampoline.h

## Purpose
This header declares Valgrind's trampoline code-page symbols and platform-specific substitution/redirection entry points that run on the simulated CPU. It primarily supports signal-return substitutes and selected libc/vsyscall replacements that cannot be implemented directly in normal translated client code.

## Important APIs/Data Structures
- `VG_(trampoline_stuff_start)` and `VG_(trampoline_stuff_end)` delimit handwritten assembly so memory-checking tools can mark the area readable.
- Linux declarations cover signal return stubs, vsyscall redirects such as `vgettimeofday`, `vtime`, `vgetcpu`, and string helper redirects for multiple architectures.
- Darwin declarations provide signal-return substitutes and string/random helper redirects.
- FreeBSD and Solaris declarations provide platform-specific signal return or string helper substitutes.
- `VG_(ppctoc_magic_redirect_return_stub)` is a ppc64 Linux special return stub used by redirected/wrapped functions.

## Control Flow
The redirection machinery resolves guest calls or special kernel/user ABI entry points to these trampoline symbols. The translated guest then executes the replacement code as simulated CPU code. For signal returns, these stubs provide addresses and routines that the signal/sigframe code can install or recognize.

## Dependencies
The header only includes `pub_core_basics.h` for Valgrind naming and base types, but the declarations depend on platform macros such as `VGP_x86_linux`, `VGP_amd64_darwin`, and `VGP_riscv64_linux`. Implementations live in assembly or platform-specific core/preload code outside this header.

## Integration Points
Core redirection, signal frame creation, VEX translation, dispatch, and platform syscall/signal wrappers consume these symbols. The comments explicitly prefer putting new replacement functions in preloaded shared objects when unwinding needs normal loader-visible DWARF metadata.

## Risks
These functions execute under simulated CPU semantics, so C ABI mistakes or wrong prototypes can corrupt guest state. Adding replacement functions here can break exception unwinding because runtime unwinders may not discover trampoline DWARF info. The declarations are heavily platform-guarded; missing an architecture macro causes build gaps on that target.

## Test/Build Signals
Architecture-specific builds are the main compile signal. Runtime signals include signal delivery/return tests, redirected libc string calls, vsyscall behavior on Linux, Darwin crash/random/string replacements, and Memcheck complaints about invalid jumps if the trampoline region is not tracked as readable.
