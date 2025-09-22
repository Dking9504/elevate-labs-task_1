README: Local Network Port Scanning with Nmap (-p, -o, -sV, -sS)

Overview
This guide covers how to perform focused, efficient port scans on your local network using Nmap’s most effective options for speed, service detection, and output management.

Prerequisites
- Nmap installed (grab it with sudo apt install nmap on Linux, or from https://nmap.org).
- Administrative or root access may be required for SYN scans.

Commands Explained

Quick Option Reference

Option      | Purpose                                         | Example
----------- | ---------------------------------------------- | -------------
-p          | Scan specific ports or port ranges              | -p 80,443,3306
-oN file    | Output scan results to a file (normal format)   | -oN scan.txt
-sV         | Service and version detection on open ports     | -sV
-sS         | TCP SYN (stealth) scan                          | -sS

Example Command

nmap -p 80,443,3306 -oN scan_results.txt -sV -sS 192.168.1.1/24

- Scans ports 80, 443, and 3306 for all hosts in the subnet.
- Uses stealth SYN scan for speed and evasion.
- Detects the running services and their versions.
- Saves the output in scan_results.txt.

What Each Option Does

- -p lets you specify which ports to check (scan only those relevant to your network, like 80, 443, 3306).
- -oN outputs the results to a readable file you can reference later or share for auditing.
- -sV provides detailed info about the type and version of the service running on each open port, making vulnerability assessment easier.
- -sS performs a SYN or stealth scan, which is fast and, in many cases, less likely to be logged by firewalls than a full connection.

Sample Output

Scan output typically includes:
- Host IP, latency.
- List of open ports and detected services.
- MAC Address of each device.
- Service info like Microsoft IIS httpd 10.0, MySQL unauthorized, etc.
- Results saved to your specified file.

Use Cases & Best Practices

- For regular security sweeps, scan only commonly used ports to save time (-p 22,80,443).
- Always output results into a file for compliance and review (-oN myscan.txt).
- Use -sV to help identify out-of-date or vulnerable software versions quickly.
- SYN scan (-sS) balances speed and stealth for most internal network scans.

References

- Nmap Official Documentation: https://nmap.org/book/man.html
