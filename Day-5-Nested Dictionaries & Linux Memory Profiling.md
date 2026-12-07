# Day 5: Nested Dictionaries & Linux Memory Profiling
- **Nested Access:** Access nested dicts via chained keys (`pod["resources"]["memory"]`). Iterate over a list of dicts using `for item in items:`.
- **`free -m` (`free` vs `available`):** Linux uses free RAM for disk caching (`buff/cache`). Always check **`available`** memory—not `free`—to know real remaining RAM before OOM occurs.
- **Buffers vs Page Cache:** Buffers cache raw disk blocks/filesystem metadata; Page Cache caches actual file contents.
- **`vmstat 1` (`si` / `so`):** High continuous Swap-In (`si`) and Swap-Out (`so`) values indicate severe memory pressure and disk thrashing.
- **Top Memory Processes:** `ps aux --sort=-%mem | head -n 6`.