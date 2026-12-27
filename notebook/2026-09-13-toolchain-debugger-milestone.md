# Debugger state and program admission · 13 September 2026

The debugger observes VM-owned frames, locals, globals and operand state.
Restart resets the invocation. Step-over and step-out follow actual call
depth. A false breakpoint condition resumes execution, and integer
comparisons preserve values beyond floating-point precision.

JSON Lines control input stays separate from program input. Output becomes
framed events. Debuggee exit produces a termination event while standalone
execution retains normal process exit. Value inspection bounds recursion,
handles cycles and produces finite JSON.

The Linux loader takes one no-follow, regular-file snapshot of at most
256 MiB before parsing either NIL encoding. Reject symlinks, pipes, growth,
metadata changes and oversized inputs. After a failed reload, verify the
previous program and selected inspection frame still work. Keep protocol
tests for clean restart, trapped exit and isolated input alongside loader
tests.

---

Source record · NIL Framework `22516aa` · `notebook/2026-09-13-toolchain-debugger-milestone.md`
