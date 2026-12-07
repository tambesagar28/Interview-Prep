# Day 2: Python Conditions & Linux Filesystem Internals
- **Python Conditions:** Use `==` for comparison (`=` is assignment). Combine conditions with `and`, `or`, `not`. Check substring membership using `"error" in log_line`.
- **Directory Execute (`x`) Permission:** Required to `cd` into a directory and access files inside it. `r` alone on a directory only lists filenames without metadata.
- **Inodes (`df -i`):** Stores file metadata (owner, permissions, block pointers), NOT filename. Running out of inodes causes "No space left on device" even when `df -h` shows free GBs.
- **Hard vs Soft Links:** Hard links share the same inode (data survives original deletion); Soft links (`ln -s`) have a different inode and point to the filename path (breaks if original is deleted).