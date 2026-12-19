# Cyber Home Lab

Hands-on write-ups from my cybersecurity home lab. I'm a licensed master electrician working toward CompTIA Security+ and Network+, and this is where I practice and document what I learn.

Each write-up covers the goal, what I did, what went wrong, how I fixed it, and what I took away from it.

## Lab setup
| Part | Details |
|---|---|
| Host | Windows 11 laptop, 16 GB RAM |
| Hypervisor | Oracle VirtualBox |
| Attacker | Kali Linux |
| Target | Metasploitable2 (intentionally vulnerable) |
| Network | Host-only adapter: the VMs can reach each other but not my home network or the internet |

## Write-ups
| # | Lab | Skills |
|---|---|---|
| 01 | [Home network inventory with Nmap](01-home-network-inventory/README.md) | Asset discovery, port scanning, hardening |
| 02 | [Building an isolated attack lab](02-kali-metasploitable-lab-setup/README.md) | Virtualization, network isolation, snapshots |
| 03 | vsftpd 2.3.4 backdoor (coming soon) | Enumeration, exploitation, Metasploit |

## Ground rules
- I only scan and attack machines I own, inside an isolated lab.
- Real IP addresses, MAC addresses and device names from my home network are left out on purpose.
