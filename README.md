# MAC Address Changer

A Python command-line tool that changes the MAC address of a network interface on Linux systems. Built as part of the [Zaid Sabih Python + Ethical Hacking from Scratch](https://www.udemy.com/course/learn-python-and-ethical-hacking-from-scratch/) course (Udemy/IBM Learning).

---

## What It Does

The tool takes a target network interface (e.g. `eth0`, `wlan0`) and a new MAC address as arguments, then:

1. Reads and displays the current MAC address of the interface
2. Brings the interface down, applies the new MAC, and brings it back up — all via `ifconfig`
3. Reads the MAC address again and confirms whether the change succeeded

---

## Usage

```bash
sudo python3 mac_changer/mac_changer.py -i <interface> -m <new_mac>
```

**Example:**

```bash
sudo python3 mac_changer/mac_changer.py -i eth0 -m 00:11:22:33:44:55
```

**Options:**

| Flag | Description |
|------|-------------|
| `-i`, `--interface` | Network interface to modify (e.g. `eth0`, `wlan0`) |
| `-m`, `--mac` | New MAC address to assign |

> Requires `root` privileges and a Linux system with `ifconfig` installed (e.g. Kali Linux).

---

## Security Concepts Demonstrated

**MAC address spoofing** is a foundational technique in network security and penetration testing. Understanding it matters for both offense and defense:

- **Anonymity and privacy** — A MAC address is a hardware identifier broadcast at Layer 2. Changing it prevents passive tracking across Wi-Fi networks (e.g. in retail environments that log device identifiers).
- **Bypassing MAC filtering** — Some networks use MAC allowlists as an access control mechanism. Spoofing a permitted MAC address demonstrates why MAC filtering alone is insufficient as a security control.
- **Identity management in assessments** — During authorized red team engagements, changing a MAC address helps avoid attribution and keep test traffic distinct from production traffic.
- **Forensics awareness** — MAC addresses appear in DHCP logs, ARP tables, and wireless capture files. Knowing how they can be changed helps defenders understand what to trust (and not trust) in network telemetry.

---

## What This Project Demonstrates Technically

| Skill | How it appears in this project |
|-------|-------------------------------|
| **CLI argument parsing** | `optparse` module with input validation and helpful error messages |
| **Subprocess execution** | `subprocess.call` and `subprocess.check_output` to invoke system commands from Python |
| **Regex parsing** | `re.search` to extract a MAC address from raw `ifconfig` output |
| **Python 3 compatibility** | `.decode()` on `check_output` bytes output for cross-version string handling |
| **Before/after verification** | Reads current MAC pre- and post-change and compares to confirm success |
| **Unix networking basics** | Interface up/down lifecycle, `ifconfig hw ether` syntax, Layer 2 addressing |

---

## Project Structure

```
MAC-changer/
├── mac_changer/
│   └── mac_changer.py   # Main script
└── README.md
```

---

## Requirements

- Linux (tested on Kali Linux)
- Python 3
- `net-tools` package (`ifconfig`)
- Root privileges (`sudo`)

No third-party Python packages required — uses only the standard library (`subprocess`, `optparse`, `re`).

---

## Disclaimer

This tool is intended for **authorized use only** — on systems and networks you own or have explicit written permission to test. Unauthorized MAC spoofing may violate local laws and network policies.
