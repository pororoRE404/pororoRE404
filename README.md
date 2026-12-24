# Halo, saya Revan
<a href="https://linkedin.com/in/usernamekamu"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>

Saya sedang membangun portofolio blue team/SOC L1 melalui lab mandiri menggunakan Wazuh, Suricata, ClamAV, tcpdump, dan Wireshark. Lab ini mensimulasikan serangan dari Kali Linux ke Metasploitable, lalu dideteksi dan dianalisis dari sisi defender.

## Objective

Saya ingin bekerja sebagai Security Operations Center (SOC) Tier 1 Analyst, dengan fokus pada monitoring log, triage alert, network traffic analysis, dan endpoint investigation.

## Skills

| Skill | Associated Project |
|---|---|
| SIEM Implementation and Log Analysis | SOC Lab Wazuh |
| Network Traffic Monitoring and Attack Detection | SOC Lab Suricata + tcpdump + Wireshark |
| Malware Detection with Antivirus | SOC Lab ClamAV + Wazuh |
| Alert Triage and Escalation | SOC Lab Wazuh |
| Manual Windows Log Analysis | Event Viewer + Hayabusa Lab |

## Tools

### Network
<div>
    <img src="https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white" />
    <img src="https://img.shields.io/badge/-Suricata-EF3B2D?&style=for-the-badge&logo=Suricata&logoColor=white" />
    <img src="https://img.shields.io/badge/-tcpdump-2E8B57?&style=for-the-badge&logoColor=white" />
</div>

### Endpoint
<div>
    <img src="https://img.shields.io/badge/-ClamAV-005571?&style=for-the-badge&logo=ClamAV&logoColor=white" />
</div>

### SIEM
<div>
    <img src="https://img.shields.io/badge/-Wazuh-0088CC?&style=for-the-badge&logo=Wazuh&logoColor=white" />
</div>

### Attack Simulation
<div>
    <img src="https://img.shields.io/badge/-Kali%20Linux-557C94?&style=for-the-badge&logo=KaliLinux&logoColor=white" />
    <img src="https://img.shields.io/badge/-Metasploitable-3B4252?&style=for-the-badge&logoColor=white" />
</div>

## Training Courses

Platform: Centri (free training)

- Introduction to Network Analysis — 100%
- Introduction to OSINT — 100%
- Introduction to Digital Forensics — 100%
- Introduction to Dark Web Operations — 100%
- Introduction to Threat Hunting — 100%
- Introduction to Vulnerability Management — 100%
- Introduction to PowerShell — 100%
- Blue Team Junior Analyst Pathway Bundle — 100%
- Blue Team Level 1 Demo — 27% (in progress)

![Centri Training](certificates/centri-training.png)

## Lab Architecture

```text
Kali Linux (attacker)
        │
        ▼
Metasploitable (target) ◄── tcpdump + Suricata (IDS)
        │
        ▼
Wazuh Agent → Wazuh Manager (SIEM) → Dashboard
        │
        ▼
Wireshark (PCAP analysis)
