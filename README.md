# Halo, saya Revan
<a href="https://www.linkedin.com/in/ahmad-revan-miftahun-najib-880343435/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>

Saya sedang membangun portofolio blue team/SOC L1 melalui lab mandiri menggunakan Wazuh, Suricata, ClamAV, tcpdump, dan Wireshark. Lab ini mensimulasikan serangan dari Kali Linux ke Metasploitable dan Juice Shop, lalu dideteksi dan dianalisis dari sisi defender.

## Objective

Saya ingin bekerja sebagai Security Operations Center (SOC) Tier 1 Analyst, dengan fokus pada monitoring log, triage alert, network traffic analysis, dan endpoint investigation.

## Skills

| Skill | Associated Project |
|---|---|
| SIEM Implementation and Log Analysis | SOC Lab Wazuh |
| Network Traffic Monitoring and Attack Detection | SOC Lab Suricata + tcpdump + Wireshark |
| Malware Detection with Antivirus | SOC Lab ClamAV + Wazuh |
| Alert Triage and Escalation | SOC Lab Wazuh |
| Web Application Attack Detection | SOC Lab OWASP Juice Shop |
| Manual Windows Log Analysis | Event Viewer + Hayabusa Lab |

## Tools

### Network
<div>
    <img src="https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white" />
    <img src="https://img.shields.io/badge/-Suricata-EF3B2D?&style=for-the-badge&logo=Suricata&logoColor=white" />
    <img src="https://img.shields.io/badge/-tcpdump-2E8B57?&style=for-the-badge&logoColor=white" />
</div>

### Endpoint / Antivirus
<div>
    <img src="https://img.shields.io/badge/-ClamAV-005571?&style=for-the-badge&logo=ClamAV&logoColor=white" />
</div>

### SIEM
<div>
    <img src="https://img.shields.io/badge/-Wazuh-0088CC?&style=for-the-badge&logo=Wazuh&logoColor=white" />
</div>

### Attack Simulation & Targets
<div>
    <img src="https://img.shields.io/badge/-Kali%20Linux-557C94?&style=for-the-badge&logo=KaliLinux&logoColor=white" />
    <img src="https://img.shields.io/badge/-Metasploitable-3B4252?&style=for-the-badge" />
    <img src="https://img.shields.io/badge/-OWASP%20Juice%20Shop-FFA500?&style=for-the-badge" />
</div>

## Training Courses

Platform: Centri (free training)

- Introduction to Network Analysis — 100%
- Introduction to OSINT — 100%
- Introduction to Digital Forensics — 100%
- Introduction to Threat Hunting — 100%
- Introduction to Vulnerability Management — 100%
- Introduction to PowerShell — 100%
- Blue Team Junior Analyst Pathway Bundle — 100%

## Projects

### [SOC Detection Lab](https://github.com/pororoRE404/Home-Lab)
Lab belajar SOC L1: Wazuh, Suricata, ClamAV, tcpdump, Wireshark. Berisi arsitektur lab, progress, dan dokumentasi use case.

## Lab Architecture

```text
Kali Linux (attacker)
        │
        ├──► Metasploitable (network/host target)
        │
        └──► Ubuntu + OWASP Juice Shop (web app target)
                    │
                    ▼
tcpdump + Suricata (IDS) → Wazuh Manager (SIEM) → Dashboard
                    │
                    ▼
             Wireshark (PCAP analysis)
