# Network Discovery Lab Notes


##Objective
To identify devices, networkrange, and exposed services in acontrolled lab environment.

## Lab Environment
- Kali Linux (Security workstation)
- Matasploitable2 (Vulnerable test machine)
- VirtualBox (Host-only network)

## Ethical Disclaimer
All activities were conductedin an isolatedlab for eduactional purposes only.


## System Identification
The hostname, active user account, and operating system details were identified to establish a baseline profile of the security workstation.
## Network Identification
The system was assigned an IP address within the 192.168.56.103/24 network range, defining the scope for all discovery activities.

## Passive Network Discovery
Passive discovery techniques were usedto identify known devices on the localnetwork without generating active probes or scans.

## Active Host Discovery
Active host discovery was performed using NMap to identify live systems within the defined network scope without conducting port scans.


## Host Identification
Discovered hosts were analyzed and correlated with system configurations to identify the security workstations , the vulnerable test machine, and supporting virtual network components.


## Service Identification

Service identification was conducted using Nmap to enumerate exposed network servicesand their versions on the authorised test machine.
