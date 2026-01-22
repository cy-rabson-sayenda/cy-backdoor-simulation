# Python Reverse Shell – Educational Cybersecurity Lab

> ⚠️ **Educational Use Only**
>
> This project was developed strictly for **learning, research, and defensive security training**.
> It demonstrates how reverse shells and command-and-control (C2) techniques work so that
> defenders can better **detect, analyze, and mitigate** them.
>
> **Do NOT deploy this code on systems you do not own or have explicit permission to test.**

---

## 📌 Overview

This lab demonstrates a **basic client–server reverse shell architecture** written in Python.
It was built to help understand:

- How attackers establish persistent outbound connections
- Command execution over sockets
- File transfer mechanisms over TCP
- Common weaknesses in naïve C2 implementations

The focus of this project is **defensive awareness**, not exploitation.

---

## 🧠 Learning Objectives

By studying this project, a security practitioner can learn:

- How reverse shells communicate over TCP sockets
- Why outbound connections often bypass perimeter firewalls
- How JSON serialization is used in C2 communications
- Common indicators of compromise (IOCs)
- Weak design patterns that security tools can detect

---

## 🏗️ High-Level Architecture


> This architecture is commonly observed in malware families and red-team tooling.

---

## 🔍 Security Implications

This project intentionally includes weaknesses to highlight detection opportunities:

- **Unencrypted traffic** (easy network inspection)
- **Hardcoded IP and port**
- **No authentication**
- **No integrity validation**
- **No sandbox or permission controls**

These flaws make it an excellent **blue-team training example**.

---

## 🛡️ Detection & Mitigation Strategies

Defenders can detect similar threats using:

- Network monitoring (IDS/IPS)
- Unexpected outbound TCP connections
- Behavioral analysis (process spawning shells)
- EDR command execution alerts
- File integrity monitoring

Mitigation includes:
- Egress traffic filtering
- Endpoint protection
- Least-privilege enforcement
- Application allow-listing

---

## 📂 Project Structure

- `server.py` – Demonstrates how a controller receives and sends commands
- `backdoor.py` – Simulates a compromised host initiating a reverse connection

---

## 🎯 Why This Project Exists

This lab was built as part of a **cybersecurity learning journey** to:

- Understand attacker techniques
- Improve defensive detection skills
- Strengthen incident response capabilities
- Gain hands-on experience beyond theory

---

## 👨‍💻 Author

**Rabson Sayenda**  
Cybersecurity | API Security | Ethical Hacking  
GitHub: https://github.com/cy-rabson-sayenda

---

## 📜 Disclaimer

The author is **not responsible** for misuse of this code.
Use responsibly, ethically, and only in authorized environments.
