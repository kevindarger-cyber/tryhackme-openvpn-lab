# TryHackMe OpenVPN Lab

## Overview

This project documents completion of the TryHackMe **OpenVPN** room using a Kali Linux virtual machine. The goal was to establish a secure VPN tunnel into the TryHackMe lab network, verify the tunnel from both the Kali and TryHackMe sides, troubleshoot connectivity issues, and validate access to an assigned lab target.

> **Lab platform:** TryHackMe  
> **Operating system:** Kali Linux  
> **Virtualization:** VirtualBox  
> **VPN client:** OpenVPN  
> **Primary skills:** Linux networking, VPN configuration, connectivity validation, troubleshooting, Nmap, curl

---

## Objectives

- Confirm OpenVPN was available on the Kali Linux VM.
- Download and use a TryHackMe `.ovpn` configuration file.
- Establish a VPN tunnel from Kali into the TryHackMe network.
- Verify the `tun0` interface and assigned VPN IP address.
- Confirm TryHackMe recognized the VPN connection.
- Reach a deployed TryHackMe lab machine.
- Troubleshoot service-access issues using ping, curl, and Nmap.
- Complete the room without publishing TryHackMe flags or VPN credentials.

---

## Lab Environment

- **Host OS:** Windows 11
- **Virtual Machine:** Kali Linux
- **Hypervisor:** Oracle VirtualBox
- **VPN:** OpenVPN
- **Training network:** TryHackMe
- **Authorized scope:** Assigned TryHackMe lab machines only

---

## Procedure

### 1. Reviewed the Linux OpenVPN Instructions

The lab provided Linux-specific OpenVPN guidance. I used my Kali Linux VM rather than the browser-based AttackBox.

![Linux OpenVPN instructions](screenshots/03-linux-openvpn-instructions.png)

### 2. Verified the OpenVPN Client

I confirmed that OpenVPN was already installed on Kali:

```bash
sudo apt install openvpn
```

The package manager reported that OpenVPN was already at the newest installed version.

![OpenVPN verification](screenshots/04-openvpn-client-verified.png)

### 3. Downloaded the TryHackMe VPN Configuration

I used the TryHackMe access page to download the OpenVPN configuration for the assigned VPN region.

> The `.ovpn` configuration file itself is intentionally **not included** in this repository.

![VPN configuration download](screenshots/06-config-file-downloaded.png)

### 4. Located the Configuration File

I verified the downloaded configuration file in Kali:

```bash
ls -la ~/Downloads
```

![Configuration file located](screenshots/07-config-file-located.png)

### 5. Started the OpenVPN Connection

From the directory containing the configuration file, I started OpenVPN:

```bash
sudo openvpn <configuration-file>.ovpn
```

The connection successfully completed initialization and created the VPN tunnel interface.

![OpenVPN connection established](screenshots/08-openvpn-connected.png)

### 6. Verified the `tun0` Interface

I independently verified that the OpenVPN tunnel interface was active:

```bash
ip addr show tun0
```

The interface was shown as `UP` and had an assigned VPN-side IP address.

![tun0 verification](screenshots/09-tun0-verified.png)

### 7. Confirmed the Connection in TryHackMe

After refreshing the TryHackMe access page, the connection status changed to **Connected**, and the internal virtual IP matched the address shown on the Kali `tun0` interface.

![TryHackMe connected status](screenshots/10-thm-connected-status.png)

---

## Troubleshooting

The troubleshooting portion became one of the most valuable parts of this lab.

### Issue 1: Tested the Local VPN Address Instead of the Target

I initially tested the VPN-assigned address of my own `tun0` interface. ICMP succeeded because I was effectively testing my own VPN interface, while HTTP failed because there was no web service listening on TCP/80.

![Initial troubleshooting](screenshots/11-troubleshooting-wrong-target.png)

**Lesson:** Always distinguish between the local VPN interface address and the remote lab target address.

### Issue 2: Target Reachable, But HTTP Port 80 Was Closed

After switching to the correct lab target, ICMP connectivity worked, but HTTP on port 80 failed. I used Nmap to identify available services:

```bash
nmap -Pn <LAB_MACHINE_IP>
```

The scan confirmed that the host was reachable and showed several open ports, including an alternate HTTPS service.

![Nmap service discovery](screenshots/12-nmap-service-discovery.png)

### Issue 3: Identified the Wrong Web Service

I tested the alternate HTTPS service:

```bash
curl -k https://<LAB_MACHINE_IP>:8443
```

The response showed an Amazon DCV interface. This proved the VPN path was working, but it was not the verification website required by the room.

![HTTPS service validation](screenshots/13-https-service-validation.png)

### Resolution

I restarted the TryHackMe lab machine, received a new assigned target IP, and retested the expected HTTP service:

```bash
curl http://<NEW_LAB_MACHINE_IP>
```

The expected connection-verification page was returned successfully. The TryHackMe flag was intentionally redacted from the portfolio screenshot.

![Successful HTTP verification](screenshots/15-http-verification-success-redacted.png)

---

## Commands Used

```bash
sudo apt install openvpn
ls -la ~/Downloads
sudo openvpn <configuration-file>.ovpn
ip addr show tun0
ping -c 4 <LAB_MACHINE_IP>
curl http://<LAB_MACHINE_IP>
nmap -Pn <LAB_MACHINE_IP>
curl -k https://<LAB_MACHINE_IP>:8443
```

A separate command reference is available in [`notes/commands-used.md`](notes/commands-used.md).

---

## Key Findings

- OpenVPN was already installed and ready to use on the Kali VM.
- The VPN tunnel successfully created the `tun0` interface.
- The VPN-side address shown in Kali matched the address reported by TryHackMe.
- Successful ICMP tests confirmed network-layer reachability to the assigned target.
- A failed HTTP connection did not mean the VPN had failed; service availability had to be tested separately.
- Nmap helped identify open services and distinguish network reachability from application availability.
- Restarting the lab machine resolved the final verification-service issue.

---

## Skills Demonstrated

- OpenVPN configuration and usage
- Linux command-line navigation
- Network interface verification
- VPN tunnel validation
- ICMP connectivity testing
- HTTP/HTTPS testing with `curl`
- Basic Nmap service discovery
- Troubleshooting and root-cause analysis
- Security-focused documentation
- Responsible handling of credentials and challenge flags

---

## Lessons Learned

The biggest takeaway from this lab was that **connectivity and service availability are separate troubleshooting layers**. A host can be reachable over the VPN while a specific application port is closed or unavailable.

The lab also reinforced the importance of checking:

1. Which IP belongs to the local VPN interface.
2. Which IP belongs to the remote target.
3. Whether the target is reachable.
4. Whether the expected service is actually listening.
5. Whether a different service or stale lab instance is causing the issue.

This troubleshooting sequence is applicable to real IT support, NOC, SOC, and cybersecurity workflows.

---

## Security Notes

- The TryHackMe `.ovpn` file is **not included** in this repository.
- TryHackMe flags are **not published**.
- Screenshots are used only to document the lab process.
- All testing was performed against authorized TryHackMe lab infrastructure.

---

## Completion

The OpenVPN room was completed successfully.

![Room completion](screenshots/14-room-completed.png)

---

## Portfolio Summary

This lab demonstrates practical experience establishing and validating an OpenVPN connection from Kali Linux to a remote cybersecurity training environment. It also documents troubleshooting of routing, addressing, service availability, and HTTP/HTTPS connectivity rather than simply showing room completion.
