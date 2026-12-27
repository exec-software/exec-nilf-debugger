# DAP execution stays on the process main thread · November 2026

AppKit requires a main-thread event loop. A new worker per continue or step
could strand a desktop resource on its original thread. Keep construction,
loading, execution, inspection and disposal together on the main thread.
One protocol reader forwards bounded requests and allows cooperative
pause and termination while instructions run.

Fourteen lifecycle sessions covered normal completion, EOF, malformed
frames and disconnects, including an open input stream. Four real desktop
sessions exercised handles across stops. Recycled thread IDs could hide
the old defect, so a separate stream observer checked the actual writer
of two output events. The Windows replay parsed 318 frames and checked
42 acknowledgement-before-continue orderings.

---

Source record · NIL Framework `22516aa` · `notebook/2026-11-11-web-runtime-parity.md`
