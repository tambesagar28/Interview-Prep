# Day 3: Python Lists/Loops & Linux Processes/OOM Killer
- **Python Lists & Loops:** `for item in items:` iterates cleanly. Use `.append()` to add items and `len()` to count.
- **Linux Process States:** `R` (Running), `S` (Sleep), `D` (Uninterruptible I/O sleep - cannot be killed by `kill -9`), `Z` (Zombie - dead child waiting for parent to reap exit code).
- **OOM Killer (`Exit Code 137`):** Triggered when system runs out of RAM/Swap. Kills highest `oom_score` process via `SIGKILL`. Verify with `dmesg -T | grep -i oom`.
- **High Load Average + Low CPU + `D` State:** Indicates severe Disk or Network I/O bottleneck, NOT CPU saturation.