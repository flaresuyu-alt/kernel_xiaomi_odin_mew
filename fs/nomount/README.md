# NoMount

Vendored from https://github.com/maxsteeel/nomount, tag v2.3.1
(commit dcd77d03e9912f397a586d7da81694d1628f170e), path `kernel/src/`.

License: GPL-2.0-only (kernel part).

The four files here (`nomount.c`, `nomount.h`, `Kconfig`, `Makefile`) are kept
byte-identical to upstream so that a future version bump is a plain copy.

Upstream integration notes:
https://github.com/maxsteeel/nomount/blob/v2.3.1/kernel/README.md

Wire protocol version is `23` (see `NOMOUNT_BASE_VERSION` in `nomount.h`).
The NoMount module ZIP requires a driver of at least v22 to install.