# Day 1: Python Basics & AWS VPC Packet Flow
- **Python Data Types:** `str`, `int`, `float`, `bool`.
- **f-strings:** `f"Host: {host}"` is the cleanest way to format strings.
- **String Methods:** `.strip()` removes whitespace, `.upper()` changes case, `.split(":")` splits string into a list.
- **Public vs Private Subnet:** Determined strictly by whether the Route Table points `0.0.0.0/0` to an Internet Gateway (IGW).
- **NAT Gateway:** Lives in a Public Subnet; allows Private Subnet instances to initiate outbound internet traffic.
- **SG vs NACL:** Security Groups are **Stateful** (return traffic auto-allowed); NACLs are **Stateless** (must explicitly allow both inbound and outbound ephemeral ports `1024-65535`).