# Day 7: Python File Handling & Linux Container Internals
- **Python File Handling:** Always use `with open("file.log", "r") as f:` so the file descriptor auto-closes. Iterate line-by-line (`for line in f:`) to keep RAM usage O(1) on multi-GB logs. Modes: `"r"` (read), `"w"` (overwrite), `"a"` (append).
- **Linux Namespaces (Visibility Isolation):** `PID` (isolated process tree), `NET` (own IP/interfaces), `MNT` (isolated filesystem), `UTS` (hostname).
- **Linux Cgroups (Resource Limits):** Enforces hard CPU and Memory ceilings per container. Exceeding cgroup memory limit triggers container-level OOMKilled (`Exit Code 137`) even if host has free RAM.
- **OverlayFS:** Combines read-only image layers (`lowerdir`) with a writable container layer (`upperdir`) using Copy-on-Write (`CoW`).