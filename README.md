# Recon-Build

**Discover. Analyze. Understand Your Attack Surface.**

Recon-Build is an independent, modular, command-line reconnaissance toolkit built with Python for authorized security assessments and security research.

## Overview

Recon-Build aims to bring multiple reconnaissance capabilities into one organized CLI toolkit, helping security researchers collect, analyze and organize information about authorized targets.

## Capabilities

The project includes development of modules for:

- DNS intelligence collection
- Domain reconnaissance
- Network and service discovery
- Origin infrastructure research
- Reconnaissance data analysis
- Structured assessment output

Capabilities may vary by module and release.

## Installation

### Requirements

- Python 3.10 or newer (verify compatibility for each module)
- Git
- Internet connectivity for modules that require external lookups

### Clone the repository

```bash
git clone https://github.com/theaeye/recon-build.git
cd recon-build
```

### Create a virtual environment

**Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Usage

Run an individual module using Python:

```bash
python recon/dns_intelligence_collector.py
```

Refer to individual module documentation for supported arguments and usage.

## Responsible Use

Recon-Build is intended for:

- Authorized penetration testing
- Security assessments
- Defensive reconnaissance
- Security research within an approved scope
- Educational purposes

Only assess systems you own or have explicit permission to test.

Users are responsible for complying with applicable laws, contracts and assessment scopes.

## Project Status

Recon-Build is under active development. Features, module interfaces and documentation may change between releases.

## Contributions

Contributions, bug reports and documentation improvements are welcome.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## Security

Please report security vulnerabilities privately through the reporting instructions in [SECURITY.md](SECURITY.md).

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details, subject to the ownership and licensing of included code and third-party components.

---

**Recon-Build — Independent Security Research Toolkit.**
