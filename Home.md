[![PyPI version](https://badge.fury.io/py/WebScripts.svg)](https://badge.fury.io/py/WebScripts)
[![Downloads](https://static.pepy.tech/personalized-badge/webscripts?period=total&units=none&left_color=black&right_color=orange&left_text=Downloads)](https://pepy.tech/project/webscripts)

# WebScripts

## Description
This package implements a web server to run scripts or executables from the command line and display the result in a web interface.

## Goals
Create a safe, secure and easy way to share console scripts and scripting environnments with your team or people without IT knowledge.
 - secure
   - [SAST - Static Application Security Testing using bandit](https://github.com/mauricelambert/WebScripts/wiki/Code-Analysis-for-Security)
   - [Web pentest using Kali Linux Web tools and my little experience in Web Hacking](https://github.com/mauricelambert/WebScripts/wiki/Pentest)
   - centralization of logs (using Syslog on Linux and Event Viewer on Windows)
   - easy to update and patch security issues on Linux (critical functions are implemented in Standard Library and are updated with your system) (WebScripts does not require any python package)
   - easy to deploy securely
     - [Apache and mod_wsgi](https://github.com/mauricelambert/WebScripts/wiki/Deployment#apache-using-wsgi-mod)
     - [nginx HTTPS proxy](https://github.com/mauricelambert/WebScripts/wiki/Deployment#nginx---as-a-proxy-https)
   - easy to configure securely [(read the documentation)](https://github.com/mauricelambert/WebScripts/wiki/)
     - INI/CFG syntax
     - JSON syntax
   - [unittest](#run-tests)

# Installation

## Requirements
This package require:
 - python3
 - python3 Standard Library

Optional on Windows:
 - pywin32 (to centralize logs in Event Viewer)

## Linux

```bash
python3 -m pip install WebScripts
```

**Upgrade:**
```bash
python3 -m pip install --upgrade WebScripts
```

## Windows

```bash
python -m pip install WebScripts
```

**Upgrade:**
```bash
python -m pip install --upgrade WebScripts
```

### Optional

To centralize logs in Event Viewer.
```bash
python -m pip install pywin32
```

## Logs directory

Create a directory named `logs` to launch the *WebScripts Server*.

```bash
mkdir logs
```

## Linux Configurations

On Linux the default configurations **may not work**, replace all *script launchers* with `python3` (default is `python`).

## Start the server

You can now start the server with this simple command:
```bash
WebScripts
```

## First connection

To log in for the first time, use the `Admin` account (username: `Admin`, password: `Admin`). I recommend changing the password **immediately**. The `Admin` account is restricted on `127.0.0.1` by default, you can use `curl` or a custom script to change the password if your server don't have a Web Browser.

## License
Licensed under the [GPL, version 3](https://www.gnu.org/licenses/).
