# Day 8: Python Error Handling/JSON & DNS/TCP Handshake
- **`try-except`:** Prevents automation scripts from crashing on bad input (`except ValueError:`).
- **`json` & `os` Modules:** Use `json.loads(str)` to parse JSON strings into dicts; use `os.getenv("VAR", "default")` for safe config/secrets.
- **DNS Resolution Order:** `/etc/hosts` -> Recursive Resolver -> Root (`.`) -> TLD (`.com`) -> Authoritative NS. Debug with `dig`.
- **TCP 3-Way Handshake:** `SYN` (`SYN_SENT`) -> `SYN-ACK` (`SYN_RECV`) -> `ACK` (`ESTABLISHED`).
- **Troubleshooting via Socket States (`ss -tan`):**
  - Stuck in `SYN_SENT`: Firewall/SG/NACL silently dropping packets (Timeout).
  - Immediate `Connection Refused`: Packet reached host, port closed (`RST` packet returned).