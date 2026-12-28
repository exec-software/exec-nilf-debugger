# NIL Debugger

`nildebugger` steps through Ny and Matrix programs running in the NIL
interpreter. It accepts textual and binary NIL. Use `--dap` for an editor
that speaks the Debug Adapter Protocol or `--json run program.nil` for the
Ny JSON Lines interface. DAP uses `Content-Length` framing over standard
input and output. Neither mode opens a network listener.

From a directory containing `main.ny`, with the NIL SDK on `PATH`, run

```sh
nilcompiler --debug-info --no-bundle --output program.nil main.ny
nildebugger --json run program.nil
```

## Source debugging

Add `--emit-binary-nil` to the compiler command for NIL v5. Source metadata is opt-in and contains absolute
source paths and lexical names; do not distribute it when those are private.
The VS Code extension automatically makes a temporary debug artifact for a
`.ny` launch, or accepts an existing `.nil` built with `--debug-info`.

The DAP adapter supports launch/configuration, exact source-path and line
breakpoints, scalar conditional breakpoints, continue, source step-in/over/out,
pause, stack frames, lexical locals, read-only name/member evaluation, aggregate
inspection, and termination. Inner shadows hide outer names only while in
scope. Values are snapshots of actual VM frames, not reconstructed execution.
Missing executable lines are reported as unverified breakpoints; no synthetic
source locations or variables are invented. Instruction-only NIL remains
usable in text/JSON modes, but DAP rejects it with a request to recompile.

Stepping into libraries requires their source-backed files (the full SDK's
`nilstd` directory supplies these). Binary-only library imports retain function
names and line hints but do not supply an editor-openable source map; source
step-in skips those bodies. A runtime failure inside one still exposes its
real function frame without inventing a source path. Synthetic `nillib://`
identities are diagnostic keys only; this adapter cannot serve embedded-source
documents until the debug artifact carries a source capsule.

DAP `launch` accepts `program`, `args`, `cwd`, `stopOnEntry` (default true),
`memoryMode` (`safe`/`gc` by default, or `unsafe`/`manual`) and the optional
boolean [`strictBounds`](docs/design/NIL-0213-honor-strict-bounds-on-dap-launch.md)
(default false). Forward `strictBounds` from `nilbuild debug-build` so an
out-of-range array access raises a fault when the project requests it.
Only one launch is accepted per adapter process. It exposes the main VM as one
thread; isolated parallel workers finish before their parent instruction
returns and are not separately step-debugged.

DAP keeps VM creation, execution, inspection and disposal on the process main
thread. A separate protocol reader accepts control requests while the VM runs;
it never inspects running VM state. Source stops preserve the UI provider's
owning thread. `pause` and `terminate` request a cooperative stop between instructions, so
blocking foreign calls, sleeps, and a running parallel-map instruction must
return before they take effect. Program stdout is streamed incrementally as
bounded output events, including while execution is running. The adapter
rejects oversized or malformed framing (8 KiB headers, 1 MiB requests).
Disconnect, EOF and complete malformed frames stop the owned session without
requiring a client to close stdin after disconnect. An adapter transport failure
gets a best-effort terminal notice; an open input stream still belongs to the
client until disconnect or EOF. Paused sessions do not pump desktop events.

Native-executable attach/DWARF, data breakpoints, hit counts, logpoints, variable
mutation, reverse execution, arbitrary expression execution, and interactive
program stdin are not implemented. DAP and JSON stdin belong exclusively to
their control protocol; a program input read encounters explicit EOF.

## Current protocol boundaries

- Program artifacts are read once as a no-follow regular-file snapshot, capped
  at 256 MiB. Symlinks, FIFOs, directories, oversized inputs, and files that
  change during the read are rejected before parsing. Secure-read, parse, and
  semantic-validation failures leave the previously validated VM program
  intact.
- In JSON Lines mode, program output is buffered until an execution command stops or terminates.
  Output-event ordering is therefore command-bounded, not live streaming.
- JSON Lines commands remain synchronous; use DAP for asynchronous pause.
- `console.read_line` deliberately receives EOF in JSON mode until an explicit
  input request/reply protocol is added. Text mode continues to use the host
  console normally.
- The PostgreSQL native runtime's connection registry remains process-global.
  Its ownership and cleanup should move behind a per-VM resource boundary
  before multiple long-lived debug sessions use it concurrently.

## Component references

- [Engineering notes](notebook/README.md)

## Source package

[NIL Framework](https://github.com/exec-software/exec-nilf) mounts this
unit at `nildebugger`. The [Execute project](djinn.nilf-debugger.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The CMake target is `nildebugger`.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build --target nildebugger
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
