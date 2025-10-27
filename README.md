# Task 1: Scan Your Local Network for Open Ports

## Objective
The main goal of this task was to find open ports in my local network using Nmap and understand how exposed a network can be if unnecessary ports are open.

## Tools Used
- Nmap (for scanning)
- Wireshark (optional, for packet analysis)

## Steps I Followed
1. Installed Nmap on my system from its official website.
2. Checked my local IP using the `ipconfig` command and found the range (192.168.1.0/24).
3. Ran the command `nmap -sS 192.168.1.0/24` to perform a TCP SYN scan.
4. Waited for the scan to finish and noted down the open ports and the IP addresses.
5. Saved the scan output using `nmap -sS 192.168.1.0/24 -oN scan_results.txt`.
6. Read about what services usually run on the open ports and what risks they might have.
7. (Optional) Used Wireshark to watch the packets sent during the scan.

## Observations
- Found some open ports like 80 (HTTP), 443 (HTTPS), and 22 (SSH).
- These are commonly used services, but they can be risky if not properly configured.
- For example, SSH (port 22) can allow remote access, so it must be secured with strong credentials or disabled if not needed.

## What I Learned
- Understood how Nmap performs a TCP SYN scan and identifies open ports.
- Learned the difference between TCP and UDP scanning.
- Realized that even normal-looking open ports can give attackers information about the network.
- Got a basic idea of how Wireshark can be used to monitor packets.

## Conclusion
This task helped me understand basic network reconnaissance and how important it is to secure open ports. I also learned how easy it is to discover open ports in a local network using free tools like Nmap.

## Files in this Repo
- **README.md** → This file (explaining what I did)
- **scan_results.txt** → Nmap scan output
  
