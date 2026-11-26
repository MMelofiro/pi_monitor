# Raspberry Pi Network & Pi-hole Monitor

A lightweight Python daemon designed to run on a Raspberry Pi to monitor local network stability, WAN connectivity, Pi-hole DNS query spikes, and system hardware health. Alerts and post-outage summaries are delivered via Telegram.

## Overview

When an internet connection drops, cloud-based monitoring tools cannot send notifications until connectivity is restored. This project solves that by running locally on the network:

* **Outage Differentiation:** Pings both the local gateway and an external DNS server (`8.8.8.8`) to determine whether a failure is caused by the local router or the ISP.
* **Offline Logging:** When an outage is detected, the script saves a diagnostic snapshot (packet loss, jitter, DNS traffic, RAM usage, and CPU temperature) to `offline_log.txt`. Once the connection returns, it sends the cached report via Telegram and clears the log.
* **Anomaly Alerts:** Monitors jitter, packet loss, and 5-minute Pi-hole DNS query volumes against configurable thresholds, using cooldown timers to prevent notification spam.
* **Hardware Telemetry:** Reads `/proc/meminfo` and `/sys/class/thermal/thermal_zone0/temp` directly to track memory usage and CPU temperature without external system-monitoring libraries.

## Repository Structure

```text
.
├── main_monitor.py      # Main execution loop, state tracking, and offline log handling
├── monitor_net.py       # ICMP ping/jitter parser and Pi-hole SQLite query counter
├── monitor_pi.py        # Linux kernel memory and temperature reader
├── send_telegram.py     # Telegram Bot API wrapper
└── .env                 # Environment variables (not tracked in git)
```

## Requirements

* Raspberry Pi (or any Debian-based Linux system) running Pi-hole
* Python 3.7+
* `requests` and `python-dotenv`

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. Install dependencies:
   ```bash
   pip install requests python-dotenv
   ```

3. Create a `.env` file in the project root with your Telegram credentials:
   ```env
   TELEGRAM_TOKEN=your_bot_token
   CHAT_ID=your_chat_id
   ```

4. Review the thresholds in `monitor_net.py` and `monitor_pi.py` to match your network environment:
   * `ROUTER_IP`: Local gateway IP address (default: `192.168.0.1`)
   * `MAX_JITTER`: Jitter threshold in ms (default: `15.0`)
   * `MAX_PACKET_LOSS`: Packet loss percentage threshold (default: `20.0`)
   * `MAX_DNS_QUERIES`: 5-minute DNS query threshold (default: `300`)
   * `MAX_TEMP` / `MAX_RAM`: Raspberry Pi alert thresholds (default: `75.0` C / `90.0`%)

## Usage

Run the monitor directly:

```bash
python3 main_monitor.py
```

For continuous background execution on a Raspberry Pi, you can run it inside a `tmux`/`screen` session or configure it as a `systemd` service.

## Sample Output

When a network threshold is exceeded, the bot sends a report formatted like this:

```text
**NETWORK WARNING**

**Warning reason(s):**
High jitter

**Complete network metrics:**
*Local Router*
Status: online
Loss: 0.0%
Jitter: 24.15 ms

*Internet (8.8.8.8):*
Status: online
Loss: 0.0%
Jitter: 26.40 ms

*Pi-hole (Last 5 min. traffic):*
Total queries: 142
---
*Pi Status:*
RAM in use: 34.2%
Temperature: 48.5 °C
```