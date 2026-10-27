# Python Installation

MHDDoS needs Python 3.11 or newer. The instructions below install a suitable interpreter and the venv tools.

## Ubuntu

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
python3 --version
```

If your Ubuntu release ships an older Python, the deadsnakes PPA has newer builds:

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12 python3.12-venv python3.12-dev
```

Use `python3.12` when creating the virtual environment.

## Debian

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
```

For an older Debian release, install a newer Python from backports or build it from source.

## Fedora and CentOS

Fedora:

```bash
sudo dnf install python3 python3-pip
```

CentOS Stream / RHEL:

```bash
sudo dnf install python3 python3-pip
```

## macOS

Install with Homebrew:

```bash
brew install python
python3 --version
```

Or download the official installer from [python.org/downloads/macos](https://www.python.org/downloads/macos/).

## Windows

Download the installer from [python.org/downloads/windows](https://www.python.org/downloads/windows/) and select **Add Python to PATH** during setup.

Verify in PowerShell:

```powershell
py -3.12 --version
```

If `py` is not available, use `python --version`.

## Virtual environment

Always install MHDDoS into a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Next step

Return to [Installation](installation) to install MHDDoS, or run:

```bash
python start.py DOCTOR
```
