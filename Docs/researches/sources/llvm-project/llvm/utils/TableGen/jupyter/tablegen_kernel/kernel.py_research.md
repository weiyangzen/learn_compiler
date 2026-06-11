# Research: sources/llvm-project/llvm/utils/TableGen/jupyter/tablegen_kernel/kernel.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/TableGen/jupyter/tablegen_kernel/kernel.py`
Implements the actual Jupyter kernel around `llvm-tblgen`. `TableGenKernel` caches the executable path, keeps cumulative `_previous_code` / `_previous_magic`, supports `%args`, `%reset`, `%noreset`, and `%config cellreset on|off`, and executes cells by piping the composed TableGen source into `subprocess.run()`.

The core study path is `get_magic()` → `should_reset()` → `get_code_and_args()` → `do_execute()`. Dependencies are `ipykernel`, `shutil.which`, environment variable `LLVM_TBLGEN_EXECUTABLE`, and the external `llvm-tblgen` binary; risks are simplistic magic parsing, state leakage across cells by design, and the “stderr wins over stdout” behavior when subprocesses emit both.
