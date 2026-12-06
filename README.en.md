# ୨୧ Authentication Security Lab

[🇧🇷 Português — full original report](README.md) · [🇬🇧 English](README.en.md)

![Educational lab](https://img.shields.io/badge/Educational-Lab-E75480)
![Kali Linux](https://img.shields.io/badge/Kali-Linux-9B79B0)
![Network security](https://img.shields.io/badge/Network-Security-B65B84)

## Executive summary

This project documents a hands-on exercise completed during the Santander Cybersecurity Bootcamp. The lab examined weak authentication across FTP, a deliberately vulnerable web application (DVWA), and SMB using Kali Linux and Metasploitable 2 virtual machines. The original report records successful test authentication for all three services, supporting recommendations to eliminate default credentials and improve monitoring.

This exercise is for educational use in explicitly authorized environments only. The findings are limited to the configured lab and do not establish that other systems are vulnerable.

## Environment

| Component | Role |
| --- | --- |
| Oracle VirtualBox | Virtualization |
| Kali Linux | Testing workstation |
| Metasploitable 2 | Deliberately vulnerable target |
| Nmap, enum4linux | Service and SMB enumeration |
| Medusa | Authentication testing |
| Firefox DevTools, FTP client, smbclient | Validation and traffic inspection |

```mermaid
flowchart LR
    H[VirtualBox host] --- N[Host-only network]
    N --- A[Kali Linux]
    N --- B[Metasploitable 2]
    B --- F[FTP]
    B --- W[DVWA]
    B --- S[SMB]
    classDef pink fill:#FADADD,stroke:#E75480,color:#563B58
    class A,B pink
```

**Scope and limitations:** The original report describes a host-only network. VirtualBox host-only networking allows communication with the host as well as the VMs; external isolation depends on the remaining network configuration. The target was reported at different private IP addresses during the exercise, and one address was also attributed to the testing VM. The exact assignments require confirmation against the original evidence.

## Methodology and observations

1. **Preparation:** The virtual machines were started and local connectivity was checked. [Environment evidence](evidencias/01-ambiente/).
2. **Enumeration:** Network services and versions were identified to understand the lab's exposed services. [Enumeration evidence](evidencias/02-enumeracao/).
3. **FTP:** Authentication testing with a small set of lab credentials demonstrated the risk of factory-default passwords. Login was confirmed using the FTP client. [FTP evidence](evidencias/03-ataque-ftp/).
4. **DVWA:** The web login flow was examined with browser developer tools. The report records successful authentication with a weak test password. [Web evidence](evidencias/04-ataque-web-dvwa/).
5. **SMB:** Account and share enumeration informed authentication testing. Successful access was validated using the SMB client and share listing. [SMB evidence](evidencias/05-ataque-smb/).

## Results

| Service | Reported result | Security implication |
| --- | --- | --- |
| FTP | Successful test login | Default credentials and unencrypted authentication |
| DVWA | Authenticated test session | Weak passwords and insufficient resistance to repeated guesses |
| SMB | Authenticated listing of shares | Weak credentials and potentially excessive share exposure |

## Mitigation recommendations

- Remove default accounts and passwords; use strong, unique credentials.
- Replace legacy FTP with an encrypted file-transfer protocol.
- Apply progressive delays or appropriate rate limits to login attempts and use MFA where supported.
- Update unsupported services and apply least-privilege access to SMB shares.
- Limit network exposure, log authentication events, and alert on repeated failures.
- Validate controls using an authorized retest.

## Repository guide

- [Original Portuguese report](README.md): detailed procedure and figures.
- [Original command reference (Portuguese)](docs/comandos.md).
- [Evidence](evidencias/): screenshots organized by phase.
- [Lab-only sample credentials](wordlists/): fixtures used in the educational experiment.

## What I learned

Service enumeration, authentication security, evidence collection, controlled lab methodology, and translating technical findings into defensive recommendations.

*Documented with curiosity and a little bit of pink. ♡*
