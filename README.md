<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/d4v1-sudo/wifi-sploit/raw/master/assets/router.jpg" style="text-align: left ; height:20%; width:20%" />
    <img src="https://github.com/d4v1-sudo/wifi-sploit/raw/master/assets/slash.png" style="text-align: center ; height:20%; width:20%" />
    <img src="https://github.com/d4v1-sudo/wifi-sploit/raw/master/assets/www.jpg" style="text-align: right ; height:20%; width:20%" />
</div>
<h3 style="text-align:center;">WiFi-Sploit</h3>
<p style="text-align:center;">
   🔒 A login cracker for any login page — Educational/Authorized Use Only
</p>

**Check out the new unified CLI: `wfs_cli.py`**

## ⚠️ Legal Disclaimer

> **This tool is for educational and authorized security testing purposes only.**
> 
> - Only use on systems you own or have explicit written permission to test
> - Unauthorized access to computer systems is illegal in most jurisdictions
> - The authors are not responsible for any misuse or damage caused by this tool
> - By using this software, you agree to use it responsibly and legally

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

---

## About

WiFi-Sploit is a credential brute-forcing tool for login pages. Originally designed for router admin interfaces, it works on any login page.

**Key Features:**
- **Three modes**: Fast `requests`-only, full `selenium` (JS support), or `auto`
- **Unified CLI** with `argparse` — no more interactive prompts
- **Rate limiting** (`--delay`) to avoid account lockouts
- **Custom element selectors** (ID, name, XPath, CSS) for Selenium mode
- **Response time anomaly detection** (timing side-channel)
- **Fallback element finding** — tries multiple strategies automatically
- **Docker support** — lightweight and full Selenium images
- **Connection reuse** — HTTP session pooling for speed

---

## Prerequisites

1. **Target access**: You must be connected to the target network (Wi-Fi/LAN)
2. **Python 3.8+** 
3. **For Selenium mode**: Firefox or Chrome + WebDriver (handled automatically in Docker)

### Install Python
- Windows: [python.org/downloads/windows](https://www.python.org/downloads/windows/)
- macOS: [python.org/downloads/macos](https://www.python.org/downloads/macos/)
- Linux: Pre-installed or `apt install python3`

---

## Installation

### Option 1: Local (pip)
```bash
git clone https://github.com/d4v1-sudo/wifi-sploit.git
cd wifi-sploit
pip install -r requirements.txt
```

### Option 2: Docker (Recommended for Selenium)
```bash
# Full version (Firefox + Chrome + Selenium)
docker-compose build wifi-sploit

# Lightweight (requests-only, ~100MB)
docker-compose build wifi-sploit-lite
```

---

## Quick Start

### 1. Find Target IP
```bash
# Linux/macOS
ip route show | grep -i 'default via' | awk '{print $3}'

# Windows
ipconfig | findstr "Default Gateway"
```
Common router IPs: `192.168.1.1`, `192.168.0.1`, `10.0.0.1`, `192.168.1.254`

See [address.md](address.md) for brand-specific defaults.

### 2. Prepare Wordlists
Default files included:
- `username.txt` — Common admin usernames
- `password.txt` — Common default passwords

Or create your own (one per line):
```bash
echo -e "admin\nroot\nuser" > my_users.txt
echo -e "admin\npassword\n123456" > my_pass.txt
```

### 3. Run Attack

**Basic (requests-only, fastest):**
```bash
python3 wfs_cli.py -u http://192.168.1.1 -U username.txt -P password.txt
```

**With rate limiting (recommended):**
```bash
python3 wfs_cli.py -u http://192.168.1.1 -U users.txt -P pass.txt --delay 2
```

**Selenium mode (JS-heavy pages):**
```bash
python3 wfs_cli.py -u http://192.168.1.1 --mode selenium -U users.txt -P pass.txt
```

**Custom HTML elements (Selenium):**
```bash
python3 wfs_cli.py -u http://192.168.1.1 --mode selenium \
  --username-by id --username-value "user_input" \
  --password-by id --password-value "pass_input" \
  --button-by xpath --button-value "//button[@type='submit']" \
  -U users.txt -P pass.txt
```

**Docker (full Selenium):**
```bash
docker-compose run --rm wifi-sploit \
  -u http://192.168.1.1 --mode selenium -U users.txt -P pass.txt
```

**Docker (lightweight):**
```bash
docker-compose run --rm wifi-sploit-lite \
  -u http://192.168.1.1 -U users.txt -P pass.txt
```

---

## CLI Reference

```
usage: wfs_cli.py [-h] -u URL [-U USERS] [-P PASSWORDS] [--mode {requests,selenium,auto}]
                  [--browser {firefox,chrome}] [--no-headless]
                  [--username-by {id,name,xpath,css,class,tag}] [--username-value VALUE]
                  [--password-by {id,name,xpath,css,class,tag}] [--password-value VALUE]
                  [--button-by {id,name,xpath,css,class,tag}] [--button-value VALUE]
                  [--delay DELAY] [--timeout TIMEOUT] [--verify-ssl]
                  [--expr EXPR] [--stop-on-error]

Required:
  -u, --url URL              Target login page URL (e.g., http://192.168.1.1/login.html)

Wordlists:
  -U, --users FILE           Usernames wordlist (default: username.txt)
  -P, --passwords FILE       Passwords wordlist (default: password.txt)

Mode:
  --mode {requests,selenium,auto}
                             Attack mode (default: auto)
  --browser {firefox,chrome} Browser for selenium mode (default: firefox)
  --no-headless              Show browser window (debugging)

Element Selectors (Selenium only):
  --username-by STRATEGY     Locator: id, name, xpath, css, class, tag
  --username-value VALUE     Element identifier
  --password-by STRATEGY     Locator: id, name, xpath, css, class, tag
  --password-value VALUE     Element identifier
  --button-by STRATEGY       Locator: id, name, xpath, css, class, tag
  --button-value VALUE       Element identifier

Timing:
  --delay SECONDS            Delay between attempts (default: 0)
  --timeout SECONDS          Request/page timeout (default: 10)

SSL/Security:
  --verify-ssl               Verify SSL certificates (default: false)

Detection:
  --expr EXPRESSION          Custom error expression (repeatable)
  --stop-on-error            Stop on request errors

Examples:
  # Basic
  wfs_cli.py -u http://192.168.1.1
  
  # With custom wordlists + delay
  wfs_cli.py -u http://192.168.1.1 -U my_users.txt -P my_pass.txt --delay 1.5
  
  # Selenium with custom elements
  wfs_cli.py -u http://router/login --mode selenium \
    --username-by name --username-value "usr" \
    --password-by name --password-value "pwd" \
    --button-by css --button-value ".login-btn"
  
  # Custom error expressions
  wfs_cli.py -u http://target --expr "login failed" --expr "invalid credentials"
```

---

## Scripts Overview

| Script | Mode | Use Case |
|--------|------|----------|
| `wfs_cli.py` | **All** | **Main unified CLI (recommended)** |
| `wfs.py` | Requests | Legacy simple script |
| `wfs-browser.py` | Selenium (Firefox) | Legacy with auto-fallback |
| `wfs-browser-input.py` | Selenium + Custom Elements | Legacy v1 |
| `wfs-browser-input-2.0.py` | Selenium + Fallbacks + Timing | Legacy v2 (most features) |

> **Note**: The legacy scripts are kept for compatibility. Use `wfs_cli.py` for new work.

---

## How Success Detection Works

The tool detects **failed** logins by searching for error expressions in the response:
- Default: `error`, `incorrect`, `failure`, `try`, `again`, `invalid`, `denied`, `unauthorized`
- **Success = none of these expressions found** in the response
- Add custom expressions with `--expr "your error text"`

**Important**: Ensure your target's error message contains one of these words. Some pages show "Invalid credentials" — add `--expr "credentials"`.

See [HTML.md](HTML.md) for examples.

---

## Docker Usage

### Build
```bash
# Full (Selenium + Firefox + Chrome) ~1.5GB
docker-compose build wifi-sploit

# Lite (requests only) ~100MB
docker-compose build wifi-sploit-lite
```

### Run
```bash
# Interactive (host network needed for local IPs)
docker-compose run --rm wifi-sploit -u http://192.168.1.1 --mode selenium

# With custom wordlists
docker-compose run --rm -v $(pwd)/wordlists:/app/wordlists wifi-sploit \
  -u http://192.168.1.1 -U /app/wordlists/users.txt -P /app/wordlists/pass.txt
```

**Note**: `network_mode: host` is required to access LAN IPs like `192.168.x.x`.

---

## Security Features

- **Rate limiting** (`--delay`) — Prevents account lockouts
- **Timeout** (`--timeout`) — Prevents hanging on slow targets
- **SSL verification** (`--verify-ssl`) — Optional cert validation
- **Non-root Docker user** — Container runs as `wfsuser`
- **Capability dropping** — Minimal Linux capabilities

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure code passes basic linting
5. Submit a PR

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Acknowledgments

- Default wordlists compiled from public router default credentials
- Selenium team for browser automation
- Requests team for HTTP library

---

**Remember**: Only test systems you own or have permission to test. Unauthorized access is a crime.

<br />

![Hello !](https://api.visitorbadge.io/api/VisitorHit?user=kevinadhiguna&repo=wifi-sploit&label=thanks%20for%20dropping%20in%20!&labelColor=%23000000&countColor=%23FFFFFF)