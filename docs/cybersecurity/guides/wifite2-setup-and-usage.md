---
title: "Wifite2 Setup and Usage"
category: cybersecurity
type: guide
platform:
  - linux
software_version: "wifite2 (3.0.0+ on Kali)"
status: research-based
created: 2026-12-26
last_verified: ""
references:
  - title: "Wifite2 Official GitHub Repository (derv82/wifite2)"
    url: "https://github.com/derv82/wifite2"
  - title: "Kali Linux Tools — wifite"
    url: "https://www.kali.org/tools/wifite/"
---

# Wifite2 Setup and Usage

> **Purpose:** Install, verify, and safely operate **Wifite2** (`wifite`) inside an authorized wireless testing laboratory on Linux (primarily Kali Linux or ParrotSec OS).
>
> **Status:** `research-based` — Derived from the upstream `derv82/wifite2` README and Kali Linux tool documentation. Not yet executed or verified in this repository's lab environment.
>
> **Authorization Notice:** Wifite2 is a dual-use wireless security auditing tool. **Only run it against wireless access points, routers, and client devices you own or have explicit written permission to test.** Unauthorized deauthentication, capture, or credential auditing is illegal in most jurisdictions and disrupts nearby networks.

## What Wifite2 Is

**Wifite2** is a Python automation wrapper that orchestrates existing Linux wireless-auditing utilities (such as the `aircrack-ng` suite, `reaver`, `bully`, `tshark`, and `hcxdumptool`) to streamline repeatable wireless security assessments.

Because it is an orchestrator rather than a standalone driver or cracker, most troubleshooting issues come from **underlying tools, wireless adapter chipsets, or conflicting network services** rather than Wifite2 itself.

> **Version note:** Kali Linux's `wifite` package tracks Wifite2 (3.0.0+ as documented on Kali's tool page). If you clone from `github.com/derv82/wifite2`, check available flags locally with `wifite --help` because flags vary between older 2.x forks and newer 3.x releases.

---

## Prerequisites

- **Operating System:** **Kali Linux** or **ParrotSec OS** recommended (up-to-date wireless drivers and pre-packaged tools). Other Debian-based distributions can work if dependencies are installed.
- **Hardware:** A wireless network adapter whose Linux driver supports **Monitor Mode** and **packet injection**.
  - Built-in laptop Wi-Fi cards often lack reliable injection or monitor mode support.
  - Inside a Virtual Machine (VirtualBox/VMware), a **USB passthrough wireless adapter** is required; bridged/NAT virtual NICs cannot enter monitor mode.
- **Privileges:** Root privileges (`sudo`) are required to switch wireless interfaces into monitor mode and run underlying capture/injection tools.
- **Isolated Lab Environment:** A dedicated test router/AP configured with a test SSID (e.g., `<LAB_SSID>`) and test passphrase so nearby networks are unaffected.

### Required & Optional Dependencies

| Tool / Package | Requirement | Role in Wifite2 |
| :--- | :--- | :--- |
| `python3` | Required | Runs the Wifite2 script |
| `aircrack-ng` suite | Required | Includes `airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng` |
| `iwconfig` / `ifconfig` (or `iproute2` & `net-tools`) | Required | Detects and manages wireless interfaces and monitor mode |
| `tshark` (Wireshark CLI) | Optional (recommended) | Detects WPS networks and inspects WPA handshake captures |
| `reaver` / `bully` | Optional | WPS Pixie-Dust and online PIN auditing |
| `pixiewps` | Optional | Offline WPS Pixie-Dust attacks |
| `hashcat` / `cowpatty` | Optional | Offline handshake/PMKID auditing |
| `hcxdumptool` / `hcxtools` | Optional | Alternative PMKID/handshake capture workflow |
| `macchanger` | Optional | MAC address randomization |

---

## Environment Preparation

1. **Confirm your wireless interface is detected**
   - **Purpose:** Verify Linux sees a wireless interface before running Wifite2.
   - **Where to run:** Linux terminal (`bash`).

   ```bash
   iwconfig
   ```

   - **Expected result:** Output lists a wireless interface (e.g., `wlan0`) with IEEE 802.11 extensions. Ethernet/loopback interfaces report `no wireless extensions`.

2. **Test whether conflicting services are running**
   - **Purpose:** Identify processes like `NetworkManager` or `wpa_supplicant` that can interfere with monitor mode.
   - **Where to run:** Linux terminal (`bash`).
   - **Prerequisites:** `aircrack-ng` installed, `sudo` privileges.
   - **Warning:** Running `sudo airmon-ng check kill` later **disconnects active Wi-Fi/NetworkManager connections**. Only use it when you do not depend on that Wi-Fi connection (e.g., via console or separate wired interface).

   ```bash
   sudo airmon-ng check
   ```

---

## Installation

### Option A: Package Manager (Recommended on Kali Linux / Debian)

1. **Install `wifite` and core utilities**
   - **Purpose:** Install the distribution-maintained version of Wifite2 along with its declared dependencies.
   - **Where to run:** Linux terminal (`bash`).
   - **Prerequisites:** `sudo` privileges and internet access.

   ```bash
   sudo apt update && sudo apt install -y wifite
   ```

   - **Explanation:** On Kali Linux, `apt` installs `wifite` together with required packages such as `aircrack-ng`, `reaver`, `tshark`, `iproute2`, `net-tools`, and Python dependencies.

### Option B: Run or Install from Source (Upstream GitHub)

1. **Clone the official repository**
   - **Purpose:** Obtain Wifite2 directly from upstream when not using Kali's package manager.
   - **Where to run:** Linux terminal (`bash`).

   ```bash
   git clone https://github.com/derv82/wifite2.git
   ```

2. **Run directly without installing system-wide**
   - **Purpose:** Test Wifite2 cleanly from the cloned directory.
   - **Where to run:** Inside the cloned `wifite2/` directory.

   ```bash
   cd wifite2
   sudo python3 Wifite.py
   ```

   - **Optional system-wide install:** `sudo python3 setup.py install` installs the `wifite` command globally (verify compatibility with your Python version if installing on newer Debian/Ubuntu systems that enforce externally managed Python environments).

---

## Verification

Check that `wifite` starts and inspect the available flags for your installed version.

```bash
wifite --help
```

```bash
wifite --version
```

- **Expected result:** Prints the usage banner, available flags, and version without Python import errors. Note whether optional tools (such as `tshark`, `reaver`, `hashcat`, or `hcxdumptool`) are flagged as missing at startup when you run Wifite2.

---

## Basic Lab Usage

> **Safety reminder:** Stop scanning as soon as your lab AP (`<LAB_SSID>`) appears, and select **only** your own lab target number. Do **not** use pillage (`-p`) or infinite (`-inf`) modes outside a completely isolated RF lab.

1. **Run Wifite2 interactively against a specific interface**
   - **Purpose:** Launch Wifite2 with explicit interface selection so it does not accidentally target the wrong NIC.
   - **Where to run:** Linux terminal (`bash`).
   - **Prerequisites:** Wireless adapter attached, `sudo` privileges.
   - **Warning:** Using `--kill` stops conflicting network services such as `NetworkManager`.

   ```bash
   sudo wifite -i <INTERFACE_NAME> --kill
   ```

   - **Argument breakdown:**
     - `-i <INTERFACE_NAME>`: Specify the wireless adapter (e.g., `wlan0` or `wlan0mon`).
     - `--kill`: Stop processes known to interfere with monitor mode.

2. **Select your lab target:** Wait for your authorized test AP (`<LAB_SSID>`) to appear, press `Ctrl+C` to stop scanning, and enter only the index number corresponding to your test AP.
3. **Skip offline cracking during capture-only lab exercises (optional):** Use `--skip-crack` when you only want to verify handshake capture mechanics and inspect the capture afterward with Wireshark/`tshark`.

### Common Command Flags

| Flag | Purpose | Notes |
| :--- | :--- | :--- |
| `-h`, `--help` | Show help and exit | Always check local flags for your exact installed version |
| `-v`, `--verbose` | Print underlying commands and output | Useful for learning what Wifite2 runs under the hood |
| `-i <INTERFACE>` | Specify wireless interface | Avoids interactive interface selection |
| `-c <CHANNELS>` | Limit scan to specific channels (e.g., `1,6,11`) | Speeds up lab scanning on a known test channel |
| `-mac`, `--random-mac` | Randomize interface MAC address | Applied before entering monitor mode |
| `--kill` | Kill conflicting processes (e.g., `NetworkManager`) | Disrupts active Wi-Fi connections until restarted |
| `-pow <DB>` | Filter targets by minimum signal strength (dB) | Helps isolate a nearby lab router |
| `--wps` | Restrict focus to WPS workflows | Requires `reaver` or `bully` and optional `pixiewps` |
| `--skip-crack` | Capture without running offline cracking | Useful for capture-only verification labs |
| `--resume` | Resume a previously interrupted session | Flag available in newer Kali/Wifite2 3.x builds |

---

## Maintenance and Upgrades

- **APT-installed (`kali` / `debian`):**

```bash
sudo apt update && sudo apt upgrade wifite
```

- **Git clone:** Run `git pull` inside the cloned `wifite2/` directory.
- **Session cleanup (3.x builds):** Use `wifite --clean-sessions` if you accumulate old session logs under `~/.wifite/sessions/`.
- **Sensitive artifacts:** Handshake captures and logs may contain Wi-Fi hashes or SSIDs. Never commit `.cap`, `.pcapng`, or `.hc22000` files to Git (`.gitignore` blocks capture extensions by default).

---

## Troubleshooting

| Symptom / Error | Likely Cause | Fix / Next Step |
| :--- | :--- | :--- |
| No wireless interface detected | Adapter not attached or VM USB passthrough disabled | Check `lsusb` and `iwconfig`; verify USB passthrough in hypervisor settings. |
| Monitor mode fails or immediately resets | `NetworkManager` / `wpa_supplicant` interference, or unsupported chipset | Re-run with `--kill`; verify chipset/driver supports monitor mode and packet injection. |
| Missing optional tool warning (e.g., `tshark`, `reaver`, `hashcat`) | Optional package not installed | Install only what your lab requires (e.g., `sudo apt install tshark`). |
| No targets appear while scanning | Wrong channel, adapter stuck, or VM/RF isolation issue | Test on a known channel with `-c <CHANNEL>`; confirm `sudo airmon-ng` sees the interface. |
| No internet/Wi-Fi after closing Wifite2 | Interface left in monitor mode or `NetworkManager` stopped | Follow the **Recovery / Rollback** steps below. |

---

## Recovery / Rollback

After finishing a lab session, restore your wireless adapter to normal **managed mode** and restart networking:

1. **Stop monitor mode** (replace `<MONITOR_INTERFACE>` with the monitor interface name, commonly `wlan0mon`):

```bash
sudo airmon-ng stop <MONITOR_INTERFACE>
```

2. **Restart `NetworkManager`:**

```bash
sudo systemctl start NetworkManager
```

3. **Verify recovery:** Run `iwconfig` to confirm the interface reports `Mode:Managed`, and check connectivity if needed.

---

## Related Documentation

- [Wireshark Introduction and Packet Analysis](../../networking/guides/wireshark-introduction.md) — Explains installing Wireshark/`tshark` and inspecting packet captures safely.

## References

- [Wifite2 Official GitHub Repository (`derv82/wifite2`)](https://github.com/derv82/wifite2) — Upstream README, requirements, dependencies, and installation methods.
- [Kali Linux Tools — `wifite`](https://www.kali.org/tools/wifite/) — Package dependencies, current tracked version (3.0.0+), and CLI flag reference.
