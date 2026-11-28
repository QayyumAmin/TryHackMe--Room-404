# Lab 5 - TryHackMe--Room-404
This repository documents the walkthrough and security investigation of the TryHackMe Room 404 lab. The assessment focuses on identifying exposed services, performing web enumeration, investigating potential information disclosure, and analysing the security weaknesses discovered throughout the lab.

MUHAMMAD QAYYUM BIN MOHD AMIN ( 52215226028 ) L01 - B02
web Enumeration and Exposed Git Repository Investigation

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
| Attacker Machine | TryHackMe AttackBox |
| Target IP Address | `10.48.131.39` |
| Operating System | Kali Linux (AttackBox) |
| Open Ports | 22, 8080 |
| Tools | Nmap, Feroxbuster, Web Browser, Linux |

4. Step

<img width="882" height="260" alt="Screenshot 2026-11-28 201217" src="https://github.com/user-attachments/assets/dad1f7b1-6192-4c28-ab49-29197a2ea609" />

Nmap was used to scan the target machine at IP address 10.48.131.39 using the -sC and -sV options. The -sC option executes Nmap's default scripts, while -sV identifies the versions of services running on open ports.

The scan identified port 22/tcp running OpenSSH and port 8080/tcp running an HTTP proxy service associated with Werkzeug and Python. These open ports indicate that the target provides SSH access and a web service that can be investigated further.

<img width="1535" height="726" alt="Screenshot 2026-11-28 201319" src="https://github.com/user-attachments/assets/6a9dbdb1-179a-4b5d-8362-efc071617719" />

The target web application was accessed through a web browser using the URL http://10.48.131.39:8080. The website displayed a page branded as Byte Lotus, describing a hotel guest experience platform.

The page was accessible over HTTP on port 8080. The visible content included navigation options such as Rooms, The App, Concierge and Stay, as well as a Reserve a Stay button. This initial inspection confirmed that the web application was functioning and could be examined further for exposed resources or security weaknesses.

<img width="1168" height="153" alt="Screenshot 2026-11-28 202928" src="https://github.com/user-attachments/assets/f7f928a4-137c-40ed-a195-7a058e55ad3b" />

In this step, Feroxbuster was installed using a shell script retrieved from its official GitHub repository. The find command was then used to locate the common.txt wordlist available in the AttackBox. Several locations containing the wordlist were identified, including the DirB wordlist directory and the SecLists directory.

The wordlist is required for directory enumeration to identify potentially accessible directories and files on the target web server.


