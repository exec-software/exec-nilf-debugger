# NIL-0213 · Honor strict array bounds on DAP launch

- **Status:** Implemented in the debugger source unit
- **Scope:** `exec-nilf-debugger`, mounted at `nildebugger`

## Context

A project can request a fault on an out-of-range array access. The debug
build reports that choice in `strictBounds`, but a debugger using the VM
default can continue past the same access that stops a normal run.

## Decision

Read the optional boolean `strictBounds` from the Debug Adapter Protocol
`launch` request. Apply it to the session VM before the first instruction.
Use `false` when the field is absent and reject values of other types.
The memory mode and entry-stop settings remain independent.

## Tradeoffs

Existing clients keep their previous behavior. A client launching a project
must forward the value returned by `nilbuild debug-build` to reproduce the
project's bounds policy. The adapter does not need to discover a manifest or
infer an edition from a compiled artifact.

## Verification

In a matching Linux framework build with testing enabled, build `nilcompiler`,
`nilinterpreter`, `nilbuild` and `nildebugger`. Run the following from the
framework root.

```sh
ctest --test-dir build --output-on-failure --no-tests=error \
  -R '^(nildebugger\.dap-protocol|nilbuild\.workspace-debug-project-contract)$'
```

The workspace fixture should stop on an out-of-bounds exception for a strict
project and finish normally for a permissive one. Also check a launch without
the field and a launch that passes the string `"true"`. The first should
preserve the default and the second should return a boolean type error.
