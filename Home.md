# MHDDoS

MHDDoS is a Python stress-testing toolkit for authorized testing. It includes Layer 4 and Layer 7 flood methods, a small web panel, and a set of network diagnostic tools.

> **Use it only on systems you own or have written permission to test.**
> Flooding third-party infrastructure is illegal in most countries and can cause real damage.

## Quick start

```bash
git clone https://github.com/MatrixTM/MHDDoS.git
cd MHDDoS
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python3 start.py DOCTOR
```

A first Layer 7 run against an authorized target:

```bash
python3 start.py GET https://example.com 0 100 http.txt 10 60
```

A first Layer 4 run:

```bash
python3 start.py UDP 192.0.2.10:80 100 60
```

## What is inside

| Part | Count | What it covers |
|:--|--:|:--|
| Layer 4 methods | 21 | TCP, UDP, SYN, Minecraft, FiveM, TeamSpeak, amplification |
| Layer 7 methods | 25 | HTTP floods and common anti-DDoS bypasses |
| Tools | 9 | DNS, CFIP, proxy checks, headers, ping, stats |
| Commands | 5 | help, stop, tools, web, doctor |
| **Total** | **60** | Attack methods plus tools and commands |

The 46 attack methods are split across [Layer 4](Layer-4-Methods) and [Layer 7](Layer-7-Methods).

## Documentation

| Page | Use it for |
|:--|:--|
| [Installation](installation) | Python, pip, Docker, and first-run checks |
| [Python Installation](Python-Installation) | Installing Python 3.11+ on common systems |
| [Usage](Usage) | CLI arguments, examples, debug mode, stop |
| [Methods](Methods) | Full method catalogue and requirements |
| [Layer 4 Methods](Layer-4-Methods) | TCP/UDP/raw-socket and amplification details |
| [Layer 7 Methods](Layer-7-Methods) | HTTP methods, proxies, TLS behaviour |
| [Proxies](Proxies) | Proxy types, file format, downloading, checking |
| [Proxy Types](Proxy-Types) | Which proxy type works where |
| [Proxy Files](Proxy-Files) | File format and automatic download |
| [Debug Mode](Debug-Mode) | Reading per-second PPS/BPS output |
| [Amplification](Amplification) | Reflector files, spoofing, and raw sockets |
| [Tools](Tools) | Tools console and the `DOCTOR` command |
| [Web Panel](Web-Panel) | Installing and running the web UI |
| [Docker](Docker) | Images, Compose, volumes, and privileges |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [FAQ](FAQ) | Short answers to common questions |
| [Development](Development) | Repository layout, linting, builds |
| [Release Process](Release-Process) | Tags, archives, and the container image |

## Requirements

- Python 3.11 or newer
- `git` while installing PyRoxy
- Node.js 18+ only if you want the web panel
- Docker only if you use the container image

Run `python3 start.py DOCTOR` after installing. It checks the Python version, imports, config, wordlists, web scripts, and raw-socket support.

## Safety

- Keep the web panel on `127.0.0.1` unless you have added authentication and TLS.
- Raw-socket methods need root on Linux or `NET_RAW` in Docker.
- Amplification methods need spoofable servers and a reflector list. They will not work from a normal home connection.
- `STOP` only stops other `start.py` processes from the same checkout.
