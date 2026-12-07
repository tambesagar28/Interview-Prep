# Day 9: Python Sets/Two-Sum & Live Nginx DNS/TCP Lab
- **Big-O Speed:** List lookup is $O(n)$; `set` and `dict` lookups are $O(1)$.
- **Python `set`:** Stores unique elements (`seen = set()`, `seen.add(x)`). Great for duplicate detection and finding common elements (`set1 & set2`).
- **Two-Sum HashMap Pattern:** Store seen values in a `dict` and check `if (target - num) in seen_map:` to find pairs in a single $O(n)$ pass.
- **DNS vs TCP Failures (Verified via Nginx Lab):**
  - `Could not resolve host`: DNS failed (`/etc/hosts` or DNS resolver has no record).
  - `Connection refused`: DNS succeeded, packet reached host, but no process is `LISTEN`-ing on that port (kernel returns TCP `RST`).
  - `Connection timed out` (`SYN-SENT`): Firewall (`iptables`/SG/NACL) silently `DROP`-ped the `SYN` packet, so `SYN-ACK` never returned.