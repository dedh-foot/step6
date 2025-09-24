# step6 — Python Port Scanner (learning project)

Small educational TCP port scanner written in Python.  
*Purpose:* a learning project to practice sockets, concurrency (threads), input validation, and basic CLI interaction.

> ⚠️ *SAFETY & LEGAL WARNING*  
> Use this tool *only* on machines you own or where you have explicit permission to scan. Unauthorized scanning can be illegal and disruptive.

## Features
- IPv4 TCP scanning using socket.connect_ex
- Configurable port range and host (interactive prompts)
- Per-scan timeout and ThreadPool concurrency for speed
- Validates user input and resolves hostnames before scanning

## Quick start (web GUI / run locally)
1. Clone the repo:
   ```bash
   git clone https://github.com/<dedh-foot>/step6.git
   cd step6

## Files
- scanner_step6.py — main scanner script (interactive + threaded)
- README.md — this file
- LICENSE — MIT license

## Recommended usage tips
- Start with small ranges (e.g., 20-30) to test quickly.
- Use localhost or a VM you control while developing.
- Increase max_workers gradually — too many threads can stress your machine or the network.

## Contributing
This is a personal learning project. If you want to contribute:
1. Fork the repo
2. Create a branch: git checkout -b feature/some-feature
3. Make your changes and commit often with clear messages
4. Open a Pull Request describing your change
