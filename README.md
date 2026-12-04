# Small Office Network: Design, Documentation and Troubleshooting

I built this small office network in Cisco Packet Tracer to practise setting up a network, writing it up properly, and fixing things when they break. It is a simulated lab, not a real company installation.

## What's in the network

- 1 router (Cisco 2911) and 1 switch (Cisco 2960)
- 1 wireless access point with 2 laptops connected over Wi-Fi
- 3 desktop PCs connected by cable
- 1 server and 1 printer
- Everything sits on one network, 192.168.10.0/24

The router is the gateway (192.168.10.1). The router, switch, server and printer have fixed addresses. The PCs and laptops get theirs from DHCP, starting at 192.168.10.100.

## IP addressing

| Device | IP address | How it gets it |
|---|---|---|
| Office-R1 (router) | 192.168.10.1 | Static |
| Office-SW1 (switch) | 192.168.10.2 | Static |
| Office-SVR1 (server) | 192.168.10.10 | Static |
| Office-PR1 (printer) | 192.168.10.20 | Static |
| PC1, PC2, PC3 | 192.168.10.101, .100, .104 | DHCP |
| LAP1, LAP2 | 192.168.10.103, .102 | DHCP |
| Office-AP1 (access point) | none needed | Layer 2 device |

The full device list, with switch ports, is in [docs/device-inventory.md](docs/device-inventory.md).

## Testing

After setting everything up I checked that the network actually worked:

| Test | Result |
|---|---|
| PC gets an address from DHCP | Pass (192.168.10.100) |
| Ping the gateway (192.168.10.1) | Pass, 4/4 replies |
| Ping the server (192.168.10.10) | Pass, 4/4 replies |
| Ping the switch (192.168.10.2) | Pass, 3/4 replies. The first request timed out, which is normal while the address is being resolved |
| Wireless laptop pings a PC | Pass, 4/4 replies |

Screenshots are in the network documentation PDF.

## Troubleshooting scenarios

I broke the network on purpose five ways, then found and fixed each fault:

1. Disabled switch port
2. Wrong subnet mask
3. DHCP failure
4. Wireless connection failure
5. Printer on the wrong network

The steps for each one are in [docs/troubleshooting-playbook.md](docs/troubleshooting-playbook.md).

## Repository contents

```
docs/       network documentation (PDF), device inventory, troubleshooting playbook
```

The main write-up is [docs/network-documentation.pdf](docs/network-documentation.pdf).

## Tools used

Cisco Packet Tracer, diagrams.net, Microsoft Word, GitHub

## What I learned

Writing the IP plan and device list before touching any settings made everything easier, because I always knew what a device should look like when it was working. Most of the faults I created were small things, like a shut-down port or a wrong mask, and checking the cable and port lights before the settings saved me time. I also found that documenting the network properly is a skill on its own, and that someone else could pick up my notes and fix the network without guessing.

## Note

This is a learning project built in a simulator. No real company, devices or passwords are involved.
