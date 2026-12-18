# Python Packet Sniffer with Scapy

A basic command-line network packet sniffing tool built with **Python** and **Scapy**. It captures network traffic and displays useful packet information, with separate capture modes for general traffic, HTTP traffic, and DNS queries.

> **Author:** Mubiana Mapalo

## Features

The program provides four menu options:

1. **Sniff all packets** – Captures packets and displays details such as the timestamp, source IP address, destination IP address, IP protocol number, and available TCP, UDP, or ICMP information.
2. **Sniff HTTP traffic only** – Captures TCP traffic on port 80 and attempts to display a preview of recognizable HTTP payload data.
3. **Sniff DNS queries only** – Captures UDP traffic on port 53 and displays DNS query names.
4. **Exit** – Closes the program.

The program displays a running packet counter and a packet summary where applicable. Press `Ctrl+C` to stop an active capture and return to the menu.

## Requirements

- Python 3
- Scapy
- Linux operating system (the script checks for root privileges)

## Installation

### 1. Check that Python 3 is installed

```bash
python3 --version
```

### 2. Install Scapy

```bash
python3 -m pip install scapy
```

If your Linux distribution manages Python packages externally, use a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install scapy
```

Some Linux systems may also require packet-capture support such as `libpcap` for BPF capture filters. Install it using your distribution's package manager if Scapy reports that a capture filter cannot be used.

## Project files

Keep the Python script and this README in the same project directory.

```text
packet-sniffer/
├── task_1.py
└── README.md
```

If you rename `task_1.py`, update the run command below to match the new filename.

## How to run

Packet capture generally requires administrator/root privileges. From the project directory, run:

```bash
sudo python3 task_1.py
```

If you created a virtual environment, activate it first and use the Python interpreter from that environment with the required privileges. Depending on your Linux setup, you may need to configure permissions so that the environment's Scapy installation is available to the command run with `sudo`.

When the menu appears, enter:

- `1` to capture all packets
- `2` to capture HTTP traffic on port 80
- `3` to capture DNS queries on UDP port 53
- `4` to exit

For an active capture, press `Ctrl+C` to stop it. The program will display the number of packets or queries captured and return to the menu.

## Example menu

```text
============================================================
PYTHON PACKET SNIFFER WITH SCAPY
Network Traffic Analysis Tool
============================================================

Options:
1. Sniff all packets
2. Sniff HTTP traffic only
3. Sniff DNS queries only
4. Exit

Select option (1-4):
```

## How it works

- **Scapy** provides the packet-capture and packet-inspection functions.
- The `sniff()` function listens for packets and calls the relevant callback function for each captured packet.
- `packet_callback()` examines general packet information and checks for IP, TCP, UDP, and ICMP layers.
- `http_packet_callback()` checks TCP traffic on port 80 and attempts to decode payload data as text.
- `dns_packet_callback()` checks for DNS query records and prints the requested domain name.
- The `main()` function displays the menu and starts the selected capture mode.

## Important notes and limitations

- **Permission:** Run the script only with the privileges required for packet capture.
- **Authorization:** Only monitor networks and devices that you own or have explicit permission to inspect. Follow applicable laws, institutional rules, and network policies.
- **HTTP and HTTPS:** This script filters for HTTP on TCP port 80. It does not decrypt HTTPS traffic, which is normally encrypted and commonly uses TCP port 443.
- **DNS coverage:** The DNS capture option filters UDP port 53; it does not capture every possible DNS transport or encrypted DNS traffic.
- **Capture duration:** The capture functions use a default count of `0`, which means they continue until interrupted.
- **Network interface:** The script does not ask the user to select an interface; Scapy uses its default interface selection.

## Troubleshooting

**The script says root privileges are required**

Run it with `sudo`:

```bash
sudo python3 task_1.py
```

**Scapy is not installed**

Install it for the Python interpreter used to run the script:

```bash
python3 -m pip install scapy
```

**No packets appear**

Check that the computer is connected to a network with traffic, that the correct interface is being used by Scapy, and that you have permission to capture traffic on that interface.

**Capture-filter errors**

On some Linux systems, install the appropriate `libpcap` package using the distribution's package manager.

## Future improvements

Possible extensions include:

- Allowing the user to choose a network interface.
- Adding packet-count or time limits.
- Saving captured packet details to a file.
- Adding IPv6 packet handling.
- Improving HTTP and DNS protocol detection.

## License

No software license is specified in the supplied project code. Add a license before redistributing the project if you want to define permissions for reuse and modification.
