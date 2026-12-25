# Danny Luong-Chau

IT Director at a commercial printer in Buffalo, NY. I own the whole stack, from firewalls, servers and Azure to the systems that feed the presses, and I still do the hands-on work. Off the clock I build self-hosted software and AI agents that follow rules.

**CCNA · Security+ · Network+ · A+ · AWS Cloud Practitioner · AI Agent Essentials**

**[Portfolio and case studies](https://ichilka.github.io)** · **[LinkedIn](https://www.linkedin.com/in/danny-luong-chau-332a352a3)**

## Recent work

- **Replaced a plant's firewall.** Rolled back when the first attempts failed, traced a layer 2 loop in the logs, then moved routing, NAT, VPN and public services over in three tested stages, in about an hour.
- **Recovered a press server that lost both disks.** Proved the backup was good and the restore client was broken, worked around it, and had the press printing within two days.
- **Put a client's .NET app live in Azure in a day.** Hosting, domain, certificate and monitoring, plus the port and split DNS faults that kept people from reaching it.
- **Traced server crashes to a Windows driver.** Read the memory dumps in WinDbg, then logged sessions by the minute until a pattern showed.
- **Wrote 74 runbooks**, and built a team of AI agents that search them before a job and update them after.

## What I build

[![The ZER0 dashboard: notes drawn as a graph, with a chat box below](zer0.png)](https://github.com/Ichilka/ZER0)

### [ZER0](https://github.com/Ichilka/ZER0)

A self-hosted AI dashboard with a memory you own. Chat or talk to it, and it files what it learns as plain Markdown notes.

- **Safety in code:** actions pass through a permission gate that no model can skip
- **Private by design:** speech runs on your server, and notes marked local only are never sent
- **Easy to run:** one command on Debian or Proxmox
- **Stack:** Python, FastAPI, React, TypeScript, Whisper, Claude Agent SDK and MCP

### [Ichilka Vault](https://github.com/Ichilka/ichilka-vault)

An Obsidian vault that Claude sets up around you and maintains. It searches before it acts, files its own work, flags notes that contradict each other, and writes new skills for tasks you repeat. The rules that matter are Python scripts and hooks, because an instruction in a text file is only a suggestion to an AI.

### Smaller projects

| Project | What it does | Built with |
|---|---|---|
| [Dynamic Data Dashboard](https://github.com/Ichilka/Dynamic-Data-Dashboard) | Reads any CSV, works out what each column holds and picks a chart that fits | Dash, pandas, Plotly |
| [Customer Feedback Analysis](https://github.com/Ichilka/Customer-Feedback-Analysis) | Scores comments by theme and tone and writes a one-page report | Python, no dependencies |
| [Book Tracker](https://github.com/Ichilka/Book_Tracker) | Shelves for what you're reading, want to read and have finished | Flask, SQLite |
| [Counter App](https://github.com/Ichilka/Counter_App) | A keyboard-driven tally counter and stopwatch | Tkinter |

## What I work with

| Area | Tools and skills |
|---|---|
| **Networks** | Routing and switching, VLANs, firewalls and NAT, VPN, DNS, UniFi |
| **Systems** | Windows Server, Active Directory, Group Policy, Hyper-V, Proxmox, Linux, Docker |
| **Cloud** | Azure, Microsoft 365, Entra ID, AWS |
| **Security and recovery** | Endpoint protection, email security, phishing simulation, backups, RAID |
| **Code** | Python, PowerShell, FastAPI, Flask, React, TypeScript |
