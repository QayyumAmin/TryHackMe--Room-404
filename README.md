# Lab 5 - TryHackMe--Room-404

MUHAMMAD QAYYUM BIN MOHD AMIN ( 52215226028 ) L01 - B02

Web Enumeration and Exposed Git Repository Investigation

1. Overview 

This repository documents the walkthrough and security investigation of the TryHackMe Room 404 lab. 
The assessment focuses on identifying exposed services, performing web enumeration, investigating potential information disclosure, and analysing the security weaknesses discovered throughout the lab.

2. Objectives

- Perform reconnaissance against the target machine.
- Identify open ports and running services.
- Conduct web directory and file enumeration.
- Investigate exposed resources.
- Examine potential Git repository exposure.
- Identify security risks and recommend mitigation strategies.

3. Lab Environment

| Item | Details |
|---|---|
| Platform | TryHackMe |
| Lab | Room 404 |
| Attacker Machine | Kali Linux (VirtualBox) |
| Target IP Address | `10.48.142.249` |
| VPN | OpenVPN (TryHackMe VPN Configuration) |
| Target Operating System | Ubuntu (identified through Nmap) |
| Open Ports | 22 (SSH), 8080 (HTTP) |
| Web Server | Werkzeug 3.0.1 |
| Programming Language | Python 3.12.3 |
| Tools Used | Nmap, Git-Dumper, Curl, Ping, Feroxbuster |
| Purpose | Web Enumeration and Exposed Git Repository Investigation |


4. Step

<img width="1920" height="983" alt="Screenshot_2026-11-30_02_54_08" src="https://github.com/user-attachments/assets/81b52d56-c114-4e00-9e27-7c2b01d45c58" />

OpenVPN was used to establish a connection between the Kali Linux machine and the TryHackMe network. The VPN configuration file provided by TryHackMe was executed through the terminal using the OpenVPN command. The connection process showed the VPN tunnel being established, allowing the Kali Linux machine to communicate with the target machine within the TryHackMe environment.

<img width="1920" height="983" alt="Screenshot_2026-11-30_02_54_16" src="https://github.com/user-attachments/assets/51a365a3-fe5c-4025-8e98-267264a7c90d" />

A ping command was executed against the target IP address 10.48.142.249 to verify network connectivity between Kali Linux and the TryHackMe target. The terminal received ICMP echo replies from the target, confirming that the target was reachable through the VPN connection. This verification was performed before continuing with further enumeration activities.

<img width="1920" height="983" alt="Screenshot_2026-11-30_02_52_28" src="https://github.com/user-attachments/assets/e6e677e8-e943-476b-ab80-dffe48975a39" />

Git-Dumper was used to retrieve the exposed Git repository from the target web server at http://10.48.142.249:8080/.git/. The tool successfully fetched the repository objects, configuration, references, logs, and other Git-related files. The repository was reconstructed locally in the recovered_files directory, allowing further inspection of the application's source code and repository history and found the flag





