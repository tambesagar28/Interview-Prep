# Day 4 : Python Dictionaries & Linux File Descriptors
- **Python Dictionaries:** Key-value store (`{}`). Use `dict.get("key", "default")` to avoid `KeyError`. Iterate with `for k, v in dict.items():`.
- **Frequency Counter Pattern:** `counts[x] = counts.get(x, 0) + 1` (Core HashMap pattern for DSA).
- **File Descriptors (FD):** Everything in Linux (files, sockets) is an FD. Limit checked via `ulimit -n` ("Too many open files" error).
- **Port Debugging:** `sudo ss -tulnp | grep :8080` or `sudo lsof -i :8080`.
- **Deleted Open File Trap:** `rm` unlinks filename, but kernel frees disk blocks only when the process closes its open FD. Find with `sudo lsof +L1` or `sudo lsof | grep deleted`; free space by restarting the process or truncating FD (`: > /proc/<PID>/fd/<FD>`).