# Day 6: Python Functions & Linux Syscalls/Logs
- **Python Functions:** Use `def func_name(arg, default=val):` and `return` (not just `print`) so output can be stored and reused.
- **`strace` (System Call Tracer):** Traces interactions between user-space process and Linux kernel.
  - Trace file/network calls: `strace -e trace=openat,connect <cmd>`
  - Attach to running PID: `sudo strace -p <PID>` (`-c` for syscall time summary).
  - Common errors: `ENOENT` (missing file), `EACCES` (permission denied), `ECONNREFUSED` (port closed).
- **`journalctl`:** Query systemd logs using `-u <service>`, `--since "1 hour ago"`, and `-p err` (priority error).
- **`dmesg -T`:** Kernel ring buffer logs (OOM killer, disk/hardware failures, driver errors).