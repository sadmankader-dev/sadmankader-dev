# Hi, I'm Sadman 👋

Computer Science student at Taylor's University, specialising in Cyber Security. I like building things that show how attacks really work, then working out how to defend against them.

## 🔭 Projects

### [Threat Detection Lab](https://github.com/sadmankader-dev/threat-detection-lab)
Detected and investigated real SSH attacks using live data from my honeypot.

- Wrote 4 detections in KQL and tested them on 1,593 real login attempts
- Found a slow attacker that my first rule missed, then wrote a second rule to catch it
- Investigated an automated attacker and mapped its behaviour to MITRE ATT&CK

`Microsoft Sentinel` `KQL` `MITRE ATT&CK`

### [Phishing Email Analyser](https://github.com/sadmankader-dev/phishing-email-analyser)
A Python tool that scores suspicious emails and explains why each one was flagged.

- Checks the sender, SPF, DKIM and DMARC results, links and attachments
- Tested it on 6 real emails and cut false alarms from 3 to 0
- Found that the fix let a fake bank email through, then added a check to catch it

`Python` `Email security` `SPF / DKIM / DMARC`

### [SSH Honeypot on Azure](https://github.com/sadmankader-dev/azure-ssh-honeypot)
A decoy server that has been recording real attacks from the internet since December 2026.

- Kept admin access separate from the honeypot
- Blocked outbound connections so it can't be used to attack others

`Cowrie` `Linux` `Azure` `iptables` `systemd`

### [AirBas](https://github.com/sadmankader-dev/airbas)
A concept website for booking plane tickets, with 3D scenes that follow your scroll. **[Try the live demo](https://sadmankader-dev.github.io/airbas/)**

- Built a five-step booking flow, with separate layouts for computers and phones
- Added a demo login with hashed passwords, account lockout and two-step codes
- Designed for accessibility, with large text, a pause motion button and reduced-motion support

`JavaScript` `Three.js` `HTML / CSS` `Figma`

## 🌱 Currently learning

Python for security automation, Linux, cloud security and log analysis with KQL

## 📫 Contact

I'm looking for a **cybersecurity internship in Malaysia, starting April 2027**.

- [LinkedIn](https://www.linkedin.com/in/sadman-kader-1a918234b/)
- sadmankader.dev@gmail.com
