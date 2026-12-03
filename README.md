<div align="center">

<img src="assets/banner.svg" width="100%" alt="lumidren: I build the security tools other people put on their wishlist" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=38BDAE&center=true&vCenter=true&width=760&lines=Mustafa+Ahmed+Gomaa+%2F%2F+lumidren;I+don%27t+use+security+tools.+I+write+them.;24+repos+in+four+months.+You%3F;Shipping+Rust+while+you+read+the+docs.;Blue+team+by+trade.+Overachiever+by+choice." alt="typing banner" />

<p>
  <a href="https://www.linkedin.com/in/lumidren"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://tryhackme.com/p/MustafaGomaa"><img src="https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe" /></a>
  <a href="mailto:mustafagomaa.edu@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=lumidren&style=for-the-badge&color=38BDAE&label=PROFILE+VIEWS" alt="profile views" />
</p>

</div>

## `$ whoami`

**Mustafa Ahmed Gomaa.** Cybersecurity & Networks at **EJUST**, class of 2027, and already bored of the syllabus.

I work the blue-team side: detection engineering, threat intel, SOC. The difference is I don't wait for a vendor to sell me the tool. Need a SIEM? [Wrote one in Go](https://github.com/lumidren/Argus-SIEM). Microsoft 365 account takeover forensics? [Built it](https://github.com/lumidren/TenantTrace). Touchpad gestures Microsoft never got around to? [Shipped them in Rust](https://github.com/lumidren/Pady), with signed auto-updates, because of course.

- 🏦 **SOC intern at CIB Egypt.** Live alerts in a real banking SOC. Not a lab. Not a CTF.
- 🏫 **IT & Systems intern at EJUST.** Active Directory and campus network ops, plus an AI academic advisor on the side.
- 🎓 **Thesis:** explainable IoT anomaly detection that runs on a Raspberry Pi.
- 📫 **mustafagomaa.edu@gmail.com.** Recruiters, the line forms on the left.

<br />

<img src="assets/receipts.svg" width="100%" alt="The receipts: 56 µs Pady latency, 2,700+ tests, 10,000 simulated IoT devices, 1M M365 records in 115.6 s, 12.7M fuzz executions with 0 crashes, 99.41% parser agreement, 5/5 formal proofs, 0 runtime npm dependencies" />

## 🖐️ Flagship: [Pady](https://github.com/lumidren/Pady)

> **The touchpad gestures Windows forgot to ship.** I got tired of waiting, so I wrote them.

<a href="https://github.com/lumidren/Pady"><img src="https://raw.githubusercontent.com/lumidren/Pady/HEAD/docs/demo.svg" width="100%" alt="Pady in action" /></a>

A gesture engine for **Windows & Linux** in **Rust + Tauri 2**. 33 three-, four- and five-finger gestures mapped to anything you want, per app.

| | |
|---|---|
| ⚡ **56 µs** | median from finger lift to the action running (`cargo bench`) |
| 🧠 **23–120 ns** | to recognize a touch frame. The touchpad sends one every 7–8 ms. Pady is bored. |
| 🪶 **~20 MB, 0 CPU** | idle footprint with the window closed. It sleeps until you touch the pad. |
| 🧪 **~266 tests + fuzzing** | every parser gets fed random device reports and configs. Nothing makes it panic. |
| 🔒 **No telemetry** | no accounts, no ads. The only network call is an update check you can switch off. |

<a href="https://github.com/lumidren/Pady"><img src="https://raw.githubusercontent.com/lumidren/Pady/HEAD/docs/screenshots/gestures.png" width="100%" alt="Pady gestures screen" /></a>

## 🖼️ The exhibit hall

Real screenshots, real repos. Click any of them and go read the code.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/Argus-SIEM"><img src="https://raw.githubusercontent.com/lumidren/Argus-SIEM/HEAD/docs/screenshots/overview.png" alt="Argus SIEM overview" /></a>
      <br /><b>Argus SIEM</b> · a multi-tenant SIEM, because buying Splunk is for people with budgets
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/CyberPulse-SOC-Suite"><img src="https://raw.githubusercontent.com/lumidren/CyberPulse-SOC-Suite/HEAD/docs/img/triage.png" alt="CyberPulse triage workspace" /></a>
      <br /><b>CyberPulse</b> · SIEM + SOAR with attack timelines and process trees
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/IronMesh-IoT-security-framework"><img src="https://raw.githubusercontent.com/lumidren/IronMesh-IoT-security-framework/HEAD/docs/images/console-alerts.png" alt="IronMesh alert center" /></a>
      <br /><b>IronMesh</b> · IoT fleet security, with firmware signed post-quantum
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/Sijill-"><img src="https://raw.githubusercontent.com/lumidren/Sijill-/HEAD/docs/screenshots/dashboard-arabic.jpg" alt="Sijill dashboard in Arabic" /></a>
      <br /><b>Sijill</b> · Egypt's data-protection law as a platform, in English <i>and</i> Arabic
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/Windows-copy-move-tool-"><img src="https://raw.githubusercontent.com/lumidren/Windows-copy-move-tool-/HEAD/docs/hero.gif" alt="Flingo flick transfer" /></a>
      <br /><b>Flingo</b> · flick a file off your phone and it lands on your PC
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lumidren/frostride"><img src="https://raw.githubusercontent.com/lumidren/frostride/HEAD/docs/marketing/screenshots/after-desktop-first-screen.png" alt="Frostride landing page" /></a>
      <br /><b>Frostride</b> · refrigerated-truck booking for Egypt, with zero runtime npm dependencies
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/lumidren/autocad-text-to-outline"><img src="https://raw.githubusercontent.com/lumidren/autocad-text-to-outline/HEAD/docs/before-after.png" alt="AutoCAD text to outline, before and after" /></a>
      <br /><b>autocad-text-to-outline</b> · a four-step manual drafting chore, now one command. Yes, I also write AutoCAD plugins.
    </td>
  </tr>
</table>

## 🏆 The trophy cabinet

| Project | What it does | The flex |
|---|---|---|
| 🛰️ [**IronMesh**](https://github.com/lumidren/IronMesh-IoT-security-framework) | Hardware-rooted security for MQTT device fleets | ML-DSA-65 firmware signing, root key split 3-of-5 with Shamir. 17 fuzz targets, 12.7M executions, 0 crashes |
| 🔬 [**Veritas DFIR**](https://github.com/lumidren/Veritas-DFIR) | Forensics pipeline, Rust core | 68 parsers at 99.41% agreement over 1.48M comparisons. 4.87 GB image in 134 s. 1,000+ tests. Ed25519-signed chain of custody |
| 👁️ [**Argus SIEM**](https://github.com/lumidren/Argus-SIEM) | Multi-tenant SIEM in Go | 17 log parsers, ~19,500 lines of Go. Chaos-tested: 120,000 events, each indexed exactly once |
| 🕵️ [**TenantTrace**](https://github.com/lumidren/TenantTrace) | Offline Microsoft 365 account-takeover forensics | 1M records in 115.6 s on 56 MB of RAM. An audit hook blocks every socket, so it physically cannot phone home |
| ⚖️ [**Sijill**](https://github.com/lumidren/Sijill-) | Readiness platform for Egypt's PDPL | 52 requirements, 129 Prowler + 12 Linux checks, 286 tests, CI on SQLite and PostgreSQL 16 |
| 🤖 [**CyberPulse**](https://github.com/lumidren/CyberPulse-SOC-Suite) | SIEM/SOAR detection lab | 51 Sigma rules + 4 correlations. 60/60 emulated attacks caught, 0/600 benign alerts raised |
| 🗳️ [**VeriVote**](https://github.com/lumidren/Blockchain-Based-Secure-Voting-System) | Zero-knowledge voting on Solidity + Circom | 5/5 Halmos proofs, Slither 0 high / 0 medium, 98.9% branch coverage, gas cut 487,956 → 310,862 |
| 🔐 [**CipherCompute**](https://github.com/lumidren/Homomorphic-Encryption-for-Data-Privacy) | ML on encrypted data (CKKS) | AUC 0.861 encrypted vs 0.861 plaintext. The model never sees the data and still doesn't miss |
| 📲 [**Flingo**](https://github.com/lumidren/Windows-copy-move-tool-) | Phone-to-PC flick transfer, Electron + Kotlin | Hand-rolled X.509 certificate in ~40 lines. 140 back-to-back transfers checked byte for byte |
| ❄️ [**Frostride**](https://github.com/lumidren/frostride) | Reefer-truck booking, Node + SQLite + Kotlin | 0 runtime npm deps, 96% server line coverage, Lighthouse 98 / 100 / 100 / 100 |
| 🧠 [**CIPHER**](https://github.com/lumidren/CIPHER) | Threat-intel platform for SOC analysts | Blowfish written from scratch. Zero crypto libraries. VirusTotal, AbuseIPDB, STIX 2.1 |
| 🎓 [**uni**](https://github.com/lumidren/uni) | Red / Blue / GRC capstone monorepo | Standard library only. Runs fully offline. Zero installs |
| 🧪 [**GUARDIAN**](https://github.com/lumidren/iot) | Behaviour-based IoT intrusion detection | 60 features, 0.05 ms median scoring, about 300× faster than scikit-learn |
| 🎮 [**Crystal Collector**](https://github.com/lumidren/crystal-collector) | 3D cyberpunk platformer, Three.js + React | Draw calls cut from 832 to 529. Security people can make games too |

<br />

<img src="assets/languages.svg" width="100%" alt="Languages by bytes of source across lumidren's public repositories" />

<img src="assets/shiplog.svg" width="100%" alt="Timeline of lumidren's public repositories in 2026" />

## 🧰 The arsenal

**Detection & monitoring**
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![QRadar](https://img.shields.io/badge/IBM%20QRadar-052FAD?style=flat-square&logo=ibm&logoColor=white)
![FortiSIEM](https://img.shields.io/badge/FortiSIEM-EE3124?style=flat-square&logo=fortinet&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma%20rules-1F2933?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square)

**Network & telemetry**
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Snort](https://img.shields.io/badge/Snort-E5332A?style=flat-square&logo=snort&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logo=nmap&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

**Languages I actually ship in**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Frameworks & platforms**
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Systems**
![Kali](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

**Frameworks in my head:** MITRE ATT&CK · Cyber Kill Chain · Diamond Model · STIX 2.1 · ETSI EN 303 645<br />
**Networking:** TCP/IP · VLSM · 802.1Q VLANs · OSPF · BGP · NAT · IPSec VPN · AAA/RADIUS

## 📜 Paperwork (for the recruiters)

**Student Intern, IT & Systems**, EJUST · *Aug 2026 to present*<br />
Active Directory administration, campus network operations, and an AI-powered academic advisor.

**SOC Summer Intern**, CIB Egypt · *Jun 2026 to Jul 2026*<br />
Tier-1 monitoring, alert triage and log analysis in a live enterprise banking SOC.

**Certifications**
- **TryHackMe:** SOC Level 1, Security Engineer *(2026)*
- **Cisco:** Cybersecurity Engineer (DEPI, 2025), CyberOps Associate (NTI, 2025), CCNP ENCOR (NTI, 2025), CCNA (NTI, 2023)
- **Also:** Vulnerability Analyst & Penetration Tester (DEPI) · HCIA Security (Huawei/NTI) · Ethical Hacking (NTI)

<br />

<div align="center">

<img src="https://streak-stats.demolab.com?user=lumidren&theme=dark&hide_border=true&background=0B0F14&ring=38BDAE&fire=F5A524&currStreakLabel=38BDAE&sideLabels=A9B4BF&dates=6B7785&stroke=1F2933&sideNums=F2F5F7&currStreakNum=F2F5F7" width="100%" alt="GitHub streak" />

<br /><br />

<img src="assets/footer.svg" width="100%" alt="connection closed by lumidren" />

</div>
