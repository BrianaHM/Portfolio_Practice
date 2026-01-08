Virtual Router & Network Traffic Analysis Lab

**Author:** Briana Hammond‑Morris  
**Environment:** VirtualBox (Router VM + Client VM)  
**Tools:** Ubuntu/Linux, UFW, tshark, ping, curl, ssh, telnet, ftp, netcat

---
Overview

This project is a fully virtualized cybersecurity lab built using VirtualBox. I created a custom router virtual machine (VM) and a client VM connected through an isolated internal network. On the router, I configured firewall rules with UFW, enabled routing, and captured traffic using `tshark`. On the client, I generated different types of network traffic (ICMP, DNS, SSH, HTTP, Telnet, FTP, and port scans) to observe how the firewall and network behaved.

My goal was to understand how packets move through a network, how firewalls enforce security policies, and how different protocols appear in real packet captures. This lab gave me a safe environment to “see” network security in action.

---

Network topology
[ Router VM ]
  enp0s8 — 192.168.20.1  (active interface)
  enp0s3 — unused
        |
        |  Internal Network: "intnet2"
        |
[ Client VM ]
  192.168.20.2


All packet captures were performed on the router’s internal interface enp0s8.

---

VirtualBox configuration

Router VM

• Adapter 1: Internal Network (intnet2)
• Adapter 2: Unused
• OS: Ubuntu (server/desktop)
• IP forwarding: Enabled
• Firewall: UFW (Uncomplicated Firewall)


Client VM

• Adapter 1: Internal Network (intnet2)
• OS: Ubuntu (server/desktop)
• Static IP: 192.168.20.2


Both VMs are completely isolated from the physical network. All testing happens inside this virtual lab.

---

IP and interface configuration

Router VM

• Interface: enp0s8• IP: 192.168.20.1
• Role: Default gateway for the client

• Interface: enp0s3• Status: Unused in this lab



Client VM

• Interface: enp0s3 or ens33 (depending on Ubuntu/VirtualBox naming)• IP: 192.168.20.2
• Gateway: 192.168.20.1



---

Firewall rules (UFW)

On the router VM, I used UFW to enforce simple but meaningful security policies:

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Block insecure legacy services
sudo ufw deny 21      # FTP
sudo ufw deny 23      # Telnet

# Allow secure remote access
sudo ufw allow 22     # SSH

# Allow traffic from the internal subnet
sudo ufw allow from 192.168.20.0/24

# Enable the firewall
sudo ufw enable

# Check status
sudo ufw status verbose


Intent:

• Reduce attack surface by blocking Telnet and FTP
• Allow SSH as a secure administrative protocol
• Keep the lab isolated while allowing controlled internal traffic


---

Traffic generation (client VM)

From the client VM (192.168.20.2), I generated different types of traffic toward the router (192.168.20.1):

# Basic connectivity
ping 192.168.20.1

# Secure protocol (allowed)
ssh 192.168.20.1

# Legacy/insecure protocols (blocked by firewall)
telnet 192.168.20.1
ftp 192.168.20.1

# HTTP test to a non-existent web service
curl http://192.168.20.1

# Simple port scan across common ports
nc -zv 192.168.20.1 1-1024

# DNS queries (when configured to use external resolvers)
dig ubuntu.com
nslookup ntp.ubuntu.com


These commands allowed me to see how each protocol behaved when allowed, blocked, or misconfigured.

---

Packet capture with tshark (router VM)

On the router VM, I used tshark to capture and filter packets on enp0s8:

# General capture on the internal interface
sudo tshark -i enp0s8

# Focus on SSH traffic
sudo tshark -i enp0s8 -f "port 22"

# Focus on DNS traffic
sudo tshark -i enp0s8 -f "port 53"

# Focus on Telnet attempts
sudo tshark -i enp0s8 -f "port 23"

# Focus on HTTP attempts
sudo tshark -i enp0s8 -f "port 80"


Capturing directly on the router’s internal interface let me see both successful and blocked traffic as it crossed the firewall.

---

Key observations

ICMP (ping)

• Echo requests and replies between 192.168.20.2 and 192.168.20.1 were visible.
• Confirmed basic connectivity and correct IP/gateway setup.


SSH (port 22)

• TCP three-way handshake (SYN, SYN/ACK, ACK) was visible.
• Followed by SSH protocol negotiation and key exchange messages.
• Demonstrated that allowed secure services behave as expected through the firewall.


DNS (port 53)

• When the client tried to resolve external names using unreachable DNS servers, I saw repeated TCP SYN retransmissions.
• This showed how misconfigured DNS or unreachable upstream servers appear in packet captures.


HTTP (port 80)

• Connection attempts resulted in RST packets from the router (no service listening).
• Demonstrated how closed ports behave differently from firewall-blocked ports.


Telnet and FTP (ports 23 and 21)

• Connection attempts were blocked by UFW.
• Packet captures showed connection refusals or immediate resets, confirming firewall enforcement of my rules.


ARP

• ARP requests and replies showed how the client discovered the router’s MAC address.
• Helped visualize basic LAN behavior and address resolution.


---

What I learned

• How to design and configure a small, isolated virtual network using VirtualBox.
• How firewall rules translate into real packet-level behavior.
• How different protocols (ICMP, DNS, SSH, HTTP, Telnet, FTP) look “on the wire.”
• How misconfigurations, like unreachable DNS servers, appear as retransmissions and timeouts.
• How tools like tshark can be used to observe and debug real network traffic.


This lab helped me move from reading about network security to directly observing it through packet captures.

---

How to reproduce this lab

1. Create two VMs in VirtualBox• Install Ubuntu (server or desktop) on both.
• Name one VM router, the other client.

2. Configure VirtualBox networking• Set both VMs’ Adapter 1 to Internal Network and use the same name, e.g. intnet2.

3. Assign IP addresses• Router: 192.168.20.1 on its internal interface.
• Client: 192.168.20.2 with gateway 192.168.20.1.

4. Enable IP forwarding on the routersudo sysctl -w net.ipv4.ip_forward=1

5. Apply UFW firewall rules on the router• Use the commands in the firewall section above.

6. Install toolssudo apt update
sudo apt install ufw tshark net-tools dnsutils netcat-openbsd openssh-server

7. Generate traffic from the client• Use the commands from the traffic generation section.

8. Capture packets on the router• Use the tshark commands from the packet capture section.



---

Repository contents

This repository is meant to document the configuration and logic behind the lab. It may include:

• README.md – This documentation
• firewall-rules.txt – The exact UFW commands used
• traffic-tests.sh – A script or list of traffic-generation commands
• tshark-captures.txt – Example tshark filter commands
• network-setup.md – Notes on IP addressing and VirtualBox setup
• screenshots/ – (Optional) Diagrams and screenshots from the lab


---

Notes

This lab is intentionally small and isolated so that I can safely experiment with firewall rules, traffic patterns, and packet analysis without affecting any real network. It serves as a foundation for building more complex environments in the future, such as adding IDS/IPS, multiple subnets, or simulating external networks.

