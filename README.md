# 🔐 Cyber Attack Simulation Lab

A hands-on cybersecurity lab environment designed to simulate real-world attacks in a controlled and ethical setup. This project demonstrates practical skills in **network scanning, exploitation, and web application security testing**.

---

## 📌 Overview

This lab was built using virtual machines to safely practice offensive security techniques. It includes **network-level and web-level attacks** using industry-standard tools.

---

## 🧱 Lab Setup

### 🔹 Environment

* Attacker Machine: Kali Linux
* Victim Machines:

  * Metasploitable 2
  * DVWA
* Virtualization: Oracle VM VirtualBox

### 🔹 Network Configuration

* Host-Only Adapter (isolated environment)
* Internal communication between attacker and victim machines

---

## 🛠 Tools Used

* Nmap – Network reconnaissance
* Metasploit – Exploitation
* Burp Suite – Web vulnerability testing
* Wireshark – Packet analysis
* Hydra – Brute force attacks

---

## 🚀 Attacks Performed

### 🔍 1. Network Scanning

* Discovered open ports and services using Nmap
* Identified running services like FTP, SSH, HTTP

---

### 💣 2. Exploitation

* Exploited vulnerable FTP service using Metasploit
* Gained shell access to target system

---

### 🌐 3. Web Application Attacks

* **SQL Injection**

  * Bypassed login authentication
* **Cross-Site Scripting (XSS)**

  * Injected malicious scripts into input fields

---

### 🔐 4. Brute Force Attack

* Used Hydra to crack login credentials

---

### 🔓 5. Privilege Escalation

* Identified misconfigurations
* Escalated privileges to gain higher-level access

---

## 📸 Screenshots



* Nmap scan results
* Exploitation success
* SQL Injection output
* XSS alert popup

---

## 📊 Key Learnings

* Understanding of real-world vulnerabilities (OWASP Top 10)
* Hands-on experience with penetration testing tools
* Importance of secure configurations and patching
* Attack lifecycle: Recon → Exploit → Post-exploitation

---

## 🛡 Mitigation Strategies

* Input validation and parameterized queries
* Use of Web Application Firewalls (WAF)
* Strong password policies and rate limiting
* Regular patching and updates
* Principle of least privilege

---

## ⚠️ Disclaimer

This project is created for **educational purposes only**.
All testing was performed in a controlled lab environment.
Do NOT attempt these techniques on unauthorized systems.

---



## 👨‍💻 Author

farooqshaik3906@gmail.com

---
