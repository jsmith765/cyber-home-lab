# 02: Building an Isolated Attack Lab (Kali + Metasploitable2)

**Date:** December 2026  
**Goal:** Build a safe, isolated lab where I can practice attacking a vulnerable machine without putting my home network at risk.

## The setup
| Part | Choice | Why |
|---|---|---|
| Host | Windows 11 laptop, 16 GB RAM | Enough memory to run two VMs at once |
| Hypervisor | Oracle VirtualBox | Free, widely used, supports snapshots |
| Attacker | Kali Linux (prebuilt VirtualBox image) | Ships with the standard security tools |
| Target | Metasploitable2 | Built to be vulnerable, made for practice |

## Step 1: Get Kali running
**Problem:** The Kali download is a compressed `.7z` archive. I opened it in 7-Zip and tried to import the VM, but it kept failing.

**Root cause:** I had only *previewed* the archive in 7-Zip. I never actually extracted it, so VirtualBox had no real files to import.

**Fix:** Fully extracted the archive to a folder, then opened the VM file from there. Kali booted right away.

**Lesson:** When something won't load, check the basics first. Are the files really where the program expects them?

## Step 2: Update and snapshot
- Ran a full system update inside Kali (`sudo apt update && sudo apt full-upgrade`).
- Took a VirtualBox **snapshot** called "Fresh install, updated" as a clean restore point. If I break something later, I can roll back in seconds instead of reinstalling.

## Step 3: Add the target and isolate the network
- Imported Metasploitable2 as a second VM.
- Set **both** VMs to the same **Host-only Adapter** network.

Host-only means the two VMs can talk to each other and to the laptop, but they can't reach my home network or the internet. That matters because Metasploitable2 is full of known holes on purpose. It should never be exposed to a real network.

## What I learned
- How VirtualBox network modes differ: **NAT** (VM gets out to the internet, nothing gets in), **Bridged** (VM joins the real network) and **Host-only** (private lab network).
- Snapshots are a safety net. Take one before anything risky.
- Isolation is the most important part of a lab. Getting it wrong could expose a vulnerable machine to real attackers.

## Next
Write-up 03: exploiting the vsftpd 2.3.4 backdoor on Metasploitable2 from Kali.
