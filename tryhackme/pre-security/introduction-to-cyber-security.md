# Introduction to Cyber Security

- **Source:** TryHackMe · Pre Security · Section 1
- **Date:** 2026-11-27

## Offensive Security Intro
- **What I learned:** Offensive security is the practice of finding vulnerabilities in systems, with permission, before criminals do. Hiding something is not the same as protecting it: a page with no links pointing to it can still be found with tools that guess common page names. Since attack techniques change constantly, security professionals need to keep learning.

- **Tool:** DIRB, a command-line tool that finds hidden pages on a website by trying common page names from a wordlist.
- **One command:** `dirb http://target.example` (tries the names in DIRB's default wordlist against the website and reports which pages exist)

- **Real-world use:** During a penetration test, a security professional checks a client's website for pages that are not linked anywhere, such as `bank.example/admin`. If the page opens without asking for a login, the tester reports it so the company can protect it with authentication instead of just hiding it.

- **Open question:** Can a company detect when someone is guessing hidden page names on its website, and how would that look in the logs?

## Defensive Security Intro
- **What I learned:** efensive security focuses on preventing attacks and on detecting and responding to them when they happen. A key part of it is threat intelligence: collecting, analyzing and sharing information about attackers, such as their tools, techniques and the files or IP addresses they use, so organizations can recognize and block threats earlier.


- **Real-world use:** An employee reports a suspicious email with an "invoice" attachment that is actually an `.exe` file. A SOC analyst checks the file's hash on VirusTotal, sees that dozens of security vendors flag it as known spyware, and blocks the file and the sender across the company so no one else opens it.

- **Open question:** If an attacker changes a malicious file slightly, its hash changes too. How do security tools still detect it?

## Careers in Cyber
- **What I learned:** An overview of common cyber security roles, such as security analyst, incident responder and penetration tester, and what each one does day to day.
- **Tool:** None, theory room.