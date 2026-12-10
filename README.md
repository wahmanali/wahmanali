<!-- ============ HEADER ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1628,50:1f6feb,100:00d4ff&height=220&section=header&text=Ali%20Wahman&fontSize=64&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=IT%20Security%20Engineering%20Student%20%7C%20SOC%20%26%20Blue%20Team&descSize=18&descAlignY=58&descAlign=50" width="100%" alt="Ali Wahman" />
</p>

<p align="center">
  <a href="https://github.com/wahmanali">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=900&color=00D4FF&center=true&vCenter=true&width=620&height=45&lines=SOC+%26+Blue+Team;Detection+Engineering;Wazuh+%C2%B7+Sysmon+%C2%B7+MITRE+ATT%26CK;Attack+%E2%86%92+Telemetry+%E2%86%92+Detection" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ali-wahman-a70245290/"><img src="https://img.shields.io/badge/LinkedIn-0a1628?style=for-the-badge&logo=linkedin&logoColor=00d4ff" alt="LinkedIn" /></a>
  <a href="mailto:aliwahman2005@gmail.com"><img src="https://img.shields.io/badge/Email-0a1628?style=for-the-badge&logo=gmail&logoColor=00d4ff" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Marrakech,%20Morocco-0a1628?style=for-the-badge&logo=googlemaps&logoColor=00d4ff" alt="Location" />
  <img src="https://img.shields.io/badge/Open%20to-SOC%20Internships-1f6feb?style=for-the-badge&labelColor=0a1628" alt="Open to SOC internships" />
</p>

<!-- ============ ABOUT ============ -->
## About

IT Security engineering student at **FST Marrakech**, focused on threat detection and defending Windows and Linux environments.
I build home labs where I attack my own infrastructure, collect the telemetry, and write the detections that catch it.
Every lab follows the same loop:

<p align="center">
  <img src="https://img.shields.io/badge/ATTACK-0a1628?style=flat-square&logo=kalilinux&logoColor=00d4ff" />
  <img src="https://img.shields.io/badge/%E2%86%92-0a1628?style=flat-square" />
  <img src="https://img.shields.io/badge/TELEMETRY-0a1628?style=flat-square&logo=windows&logoColor=00d4ff" />
  <img src="https://img.shields.io/badge/%E2%86%92-0a1628?style=flat-square" />
  <img src="https://img.shields.io/badge/DETECTION-0a1628?style=flat-square&logo=wazuh&logoColor=00d4ff" />
  <img src="https://img.shields.io/badge/%E2%86%92-0a1628?style=flat-square" />
  <img src="https://img.shields.io/badge/DOCUMENTATION-0a1628?style=flat-square&logo=github&logoColor=00d4ff" />
</p>

<!-- ============ FEATURED LABS ============ -->
## Featured Labs

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/wahmanali/goad-wazuh-detection-lab">GOAD + Wazuh Detection Lab</a></h3>
      <p>Vulnerable Active Directory domain attacked with <b>password spraying</b> and <b>AS-REP roasting</b>, then caught with custom Wazuh rules mapped to MITRE ATT&CK.</p>
      <ul>
        <li><b>T1110.003</b> correlation: 5+ failures from one IP in 60 s triggers a level 12 alert</li>
        <li>Found a real Kerberos audit blind spot that hid successful attacks</li>
      </ul>
      <img src="https://img.shields.io/badge/Active%20Directory-0a1628?style=flat-square&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Wazuh-0a1628?style=flat-square&logo=wazuh&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Sysmon-0a1628?style=flat-square&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Impacket-0a1628?style=flat-square&logo=python&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Vagrant-0a1628?style=flat-square&logo=vagrant&logoColor=00d4ff" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/wahmanali/mini-soc-honeypot-lab">Mini SOC: SSH Honeypot Lab</a></h3>
      <p>Virtualized mini SOC combining offensive tooling and defensive monitoring to simulate, detect and investigate attacks.</p>
      <ul>
        <li>Cowrie honeypot JSON logs integrated into Wazuh</li>
        <li>Custom rules for SSH authentication and command execution</li>
        <li>Hydra brute-force simulation, findings mapped to ATT&CK</li>
      </ul>
      <img src="https://img.shields.io/badge/Cowrie-0a1628?style=flat-square&logo=linux&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Wazuh-0a1628?style=flat-square&logo=wazuh&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Ubuntu%20Server-0a1628?style=flat-square&logo=ubuntu&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Hydra-0a1628?style=flat-square&logo=kalilinux&logoColor=00d4ff" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/wahmanali/keylogger-detection-study">Keylogger Detection Study</a></h3>
      <p>Educational Python keylogger built and tested only in an isolated lab, to understand how keystroke-capture malware works and how defenders detect and prevent it.</p>
      <img src="https://img.shields.io/badge/Python-0a1628?style=flat-square&logo=python&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Malware%20Analysis-0a1628?style=flat-square&logo=virustotal&logoColor=00d4ff" />
    </td>
  </tr>
</table>

<!-- ============ TOOLBOX ============ -->
## Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,kali,ubuntu,windows,powershell,bash,python,git,github&theme=dark" alt="Skill icons" />
</p>

<table>
  <tr>
    <td><b>Defensive</b></td>
    <td>
      <img src="https://img.shields.io/badge/Wazuh%20SIEM%2FXDR-0a1628?style=for-the-badge&logo=wazuh&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Sysmon-0a1628?style=for-the-badge&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Windows%20Audit%20Policies-0a1628?style=for-the-badge&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Cowrie-0a1628?style=for-the-badge&logo=linux&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Log%20Analysis-0a1628?style=for-the-badge&logo=elastic&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-0a1628?style=for-the-badge&logo=databricks&logoColor=00d4ff" />
    </td>
  </tr>
  <tr>
    <td><b>Offensive</b><br><sub>lab only</sub></td>
    <td>
      <img src="https://img.shields.io/badge/Kali%20Linux-0a1628?style=for-the-badge&logo=kalilinux&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Impacket-0a1628?style=for-the-badge&logo=python&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/NetExec-0a1628?style=for-the-badge&logo=gnubash&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Hashcat-0a1628?style=for-the-badge&logo=hackthebox&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Hydra-0a1628?style=for-the-badge&logo=gnubash&logoColor=00d4ff" />
    </td>
  </tr>
  <tr>
    <td><b>Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/Active%20Directory-0a1628?style=for-the-badge&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Windows%20Server-0a1628?style=for-the-badge&logo=windows&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Ubuntu%20Server-0a1628?style=for-the-badge&logo=ubuntu&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Cisco-0a1628?style=for-the-badge&logo=cisco&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/VMware-0a1628?style=for-the-badge&logo=vmware&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Vagrant-0a1628?style=for-the-badge&logo=vagrant&logoColor=00d4ff" />
    </td>
  </tr>
  <tr>
    <td><b>Code</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-0a1628?style=for-the-badge&logo=python&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/Git-0a1628?style=for-the-badge&logo=git&logoColor=00d4ff" />
      <img src="https://img.shields.io/badge/GitHub-0a1628?style=for-the-badge&logo=github&logoColor=00d4ff" />
    </td>
  </tr>
</table>

<!-- ============ CERTIFICATIONS ============ -->
## Certifications

<p>
  <img src="https://img.shields.io/badge/Endpoint%20Security-Cisco-1f6feb?style=flat-square&logo=cisco&logoColor=00d4ff&labelColor=0a1628" />
  <img src="https://img.shields.io/badge/Network%20Defense-Cisco-1f6feb?style=flat-square&logo=cisco&logoColor=00d4ff&labelColor=0a1628" />
  <img src="https://img.shields.io/badge/Networking%20Devices%20%26%20Initial%20Config-Cisco-1f6feb?style=flat-square&logo=cisco&logoColor=00d4ff&labelColor=0a1628" />
  <img src="https://img.shields.io/badge/Networking%20Basics-Cisco-1f6feb?style=flat-square&logo=cisco&logoColor=00d4ff&labelColor=0a1628" />
  <img src="https://img.shields.io/badge/Intro%20to%20Cybersecurity-Cisco-1f6feb?style=flat-square&logo=cisco&logoColor=00d4ff&labelColor=0a1628" />
  <img src="https://img.shields.io/badge/Learn%20Ethical%20Hacking%20From%20Scratch-Udemy-1f6feb?style=flat-square&logo=udemy&logoColor=00d4ff&labelColor=0a1628" />
</p>

<!-- ============ GITHUB STATS ============ -->
## GitHub Activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=wahmanali&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&bg_color=0a1628&title_color=00d4ff&icon_color=1f6feb&text_color=c9d1d9&ring_color=00d4ff" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wahmanali&layout=compact&hide_border=true&bg_color=0a1628&title_color=00d4ff&text_color=c9d1d9" alt="Top languages" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wahmanali/wahmanali/output/github-snake-soc.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wahmanali/wahmanali/output/github-snake.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/wahmanali/wahmanali/output/github-snake-soc.svg" />
  </picture>
</p>

<!-- ============ CURRENTLY ============ -->
## Currently

- Expanding my AD lab with **Kerberoasting** and **lateral movement** attack paths, plus the detections for each
- Writing new Wazuh rules and documenting every attack → detection loop
- Looking for a **SOC / Blue Team internship**: [let's talk](https://www.linkedin.com/in/ali-wahman-a70245290/)

<!-- ============ FOOTER ============ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:1f6feb,100:0a1628&height=120&section=footer&animation=twinkling" width="100%" alt="footer" />
</p>
