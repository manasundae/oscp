https://github.com/anshu19981/OscpCheckList2026/tree/main#14-quick-reference-card

|              | **OSCP+**                                         |
| ------------ | ------------------------------------------------- |
| Machines     | 3 standalone + 1 AD set                           |
| Points       | 3x20 + 40(AD) = 100                               |
| Pass Score   | 70 points                                         |
| AD Set       | All or nothing (40pts)                            |
| Exam Time    | 23 hrs 45 min hack + 24 hrs report                |
| Bonus Points | 10 bonus points (80% exercises + 30 lab machines) |

### Point Breakdown

| Component            | Points | Details                                       |
| -------------------- | ------ | --------------------------------------------- |
| Standalone Machine 1 | 20 pts | 10 local.txt + 10 proof.txt                   |
| Standalone Machine 2 | 20 pts | 10 local.txt + 10 proof.txt                   |
| Standalone Machine 3 | 20 pts | 10 local.txt + 10 proof.txt                   |
| AD Set (3 machines)  | 40 pts | ALL or NOTHING - must compromise entire chain |

### **Minimum Pass Scenarios**

```
Scenario A (Recommended):  Full AD (40) + 2 full standalones (40)          = 80 ✓
Scenario B:                Full AD (40) + 1 full (20) + 1 partial (10)    = 70 ✓
Scenario C:                Full AD (40) + 2 local.txt (10+10) + 1 root    = 70 ✓
Scenario D (No AD):        3 full standalones (60) + AD partial (10)       = 70 ✓
Scenario E:                2 full standalones (40) + full AD (40) - 10 err = 70 ✓
```

### BANNED / RESTRICTED TOOLS - READ CAREFULLY

| Tool / Action                             | Status                                                               |
| ----------------------------------------- | -------------------------------------------------------------------- |
| Metasploit Framework                      | ALLOWED ON ONLY 1 MACHINE (use wisely - save for hardest standalone) |
| msfvenom                                  | ALLOWED on all machines (only for payload generation)                |
| AI Tools (ChatGPT, Claude, Copilot, etc.) | COMPLETELY BANNED - Zero tolerance. Instant fail if detected.        |
| sqlmap                                    | BANNED for exploitation. Manual SQL injection only.                  |
| Auto-exploitation tools                   | BANNED (no auto-pwn, no automated exploit frameworks)                |
| Commercial tools                          | BANNED (no Burp Pro, no Cobalt Strike, no Core Impact)               |
| Spoofing / ARP attacks                    | BANNED (don't mess with the network)                                 |
### ALLOWED Tools

| ✔   | Nmap (all scripts and scans)                               |
| --- | ---------------------------------------------------------- |
| ✔   | Gobuster, Feroxbuster, Dirb, Dirsearch, ffuf               |
| ✔   | Burp Suite Community Edition (free version)                |
| ✔   | Hydra, John the Ripper, Hashcat                            |
| ✔   | Impacket suite, BloodHound, Rubeus, Mimikatz               |
| ✔   | Chisel, Ligolo-ng, SSH tunneling tools                     |
| ✔   | LinPEAS, WinPEAS, linEnum, PowerUp                         |
| ✔   | Netcat, Socat, msfvenom (payload gen only)                 |
| ✔   | Custom scripts (Python, Bash, PowerShell - you write them) |
### Exam Logistics

| Proctoring:  | Webcam + Screen sharing the entire time                             |
| ------------ | ------------------------------------------------------------------- |
| VPN:         | OffSec provides VPN connection to exam lab                          |
| OS:          | Kali Linux (official VM recommended)                                |
| Breaks:      | You can take breaks anytime (timer keeps running)                   |
| Screenshots: | MUST screenshot every flag with ipconfig/ifconfig visible           |
| Proof:       | cat local.txt and proof.txt + ip addr / ipconfig in same screenshot |

### The OSCP Mindset

| 1.  | **Try Harder is real.** When you're stuck, enumerate more. The answer is always in the enumeration. You probably missed something.            |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 2.  | **Don't rabbit hole.** If something isn't working after 30 minutes, move to something else. Come back with fresh eyes.                        |
| 3.  | **Document everything.** Write down what you tried and what you found. Future you will thank present you.                                     |
| 4.  | **Sleep before the exam.** A rested brain solves problems 10x faster than a tired one. Don't pull an all-nighter before the exam.             |
| 5.  | **Practice under exam conditions.** Set a timer, do 3 machines + 1 AD lab in 24 hours. No hints, no writeups.                                 |
| 6.  | **Read errors carefully.** Error messages are your friend. They tell you exactly what went wrong.                                             |
| 7.  | **Check the simple things first.** Default credentials, anonymous access, public exploits for known versions. Don't overthink it.             |
| 8.  | **Take breaks during the exam.** Walk around, eat food, drink water. Your brain needs fuel and rest to perform.                               |
| 9.  | **Failing is learning.** Many people fail OSCP on the first attempt. It doesn't mean you're not good enough. It means you need more practice. |
| 10. | **Enumeration is 80% of hacking.** If you enumerate well, exploitation becomes obvious. Don't skip steps.                                     |

### Common Mistakes to avoid

| ✘   | Not scanning all 65535 ports (you miss services on high ports)           |
| --- | ------------------------------------------------------------------------ |
| ✘   | Forgetting UDP scan (SNMP on UDP 161 is often the entry point)           |
| ✘   | Not checking robots.txt, sitemap.xml, page source code                   |
| ✘   | Not trying default credentials on every login page                       |
| ✘   | Spending too long on one machine (set a timer!)                          |
| ✘   | Not reading exploit code before running it (it might need modifications) |
| ✘   | Forgetting to screenshot flags                                           |
| ✘   | Bad report writing (no screenshots, missing steps, unclear explanation)  |
| ✘   | Using Metasploit on the wrong machine (save it for the hardest one)      |
| ✘   | Not practicing AD attacks enough (it's 40% of the exam!)                 |