# NIL-0193 · Keep NIL Debugger metadata out of header search

- **Status:** Implemented
- **Scope:** `exec-nilf-debugger`, mounted at `nildebugger`

## Context

Both the debugger and its sibling NIL LSP unit track package versions in files
called `version`. When either unit root is on the compiler's include path,
libc++ can resolve `<version>` to package metadata.

## Decision

Use quoted, relative includes for debugger fixtures and for the shared JSON-RPC
header. Remove both unit roots from the debugger's include directories.
Continue using the existing `nilcompiler_core` target for compiler headers.

## Tradeoffs

Relative includes depend on the stable unit mount paths, which the debugger
already uses to compile the shared JSON-RPC source. The package layout and the
JSON-RPC interface stay the same, and the build uses no compiler-specific flags.

## Verification

Build `nildebugger`, `nildebugger_core_tests` and
`nildebugger_dap_owner_tests`, then run the debugger CTest suite. Check the
compile commands for both unit roots. Run the macOS framework builds against
the updated component pin to exercise libc++.
