# 01: Home Network Inventory with Nmap

**Date:** December 2026  
**Goal:** Find out exactly what is on my home network, and close anything that shouldn't be open.

## Why this matters
You can't protect what you don't know exists. Building an asset inventory is the first step in most security frameworks. It's Control 1 in the CIS Critical Security Controls.

## What I did
1. Ran an Nmap host discovery scan across my home Wi-Fi subnet to find every live device.
2. Matched every result to a real, physical device in the house. All 11 were accounted for, with no unknown devices.
3. Port-scanned the router to see which services it was exposing.

## What I found
The router had **UPnP (Universal Plug and Play)** open. UPnP lets any device on the network ask the router to open ports to the internet automatically, with no approval. That's convenient for game consoles and smart devices, but malware on any one device could use it to open a way in from outside.

Nothing on my network needed it.

## What I fixed
Disabled UPnP in the router's admin settings.

## What I learned
- **Discovery vs. port scanning:** a host discovery scan tells you *what's there*. A port scan tells you *what it's exposing*. You need both.
- **Consumer defaults favor convenience over security.** Things like UPnP are often on out of the box.
- **Verify every fix.** A re-scan after a change is the proof that it actually worked.
- Scanning only networks you own matters. Running Nmap against someone else's network without permission can be illegal.

## Note on privacy
Real IP addresses, MAC addresses, device names and raw scan output are left out on purpose. Publishing them would hand an attacker a map of my network.
