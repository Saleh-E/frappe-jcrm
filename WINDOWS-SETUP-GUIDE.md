# Frappe v16 Windows 10 Native Setup Guide

> **Document Version:** 1.0
> **Last Updated:** February 2026
> **Target Software:** Frappe Framework v16.0.0-beta.2, ERPNext v16.0.0-beta.2, Healthcare (Marley)
> **Target Platform:** Windows 10 (64-bit)

---

## ⚠️ CRITICAL PLATFORM CONSTRAINT

> **IMPORTANT: READ BEFORE PROCEEDING**
>
> **Frappe bench CLI does NOT support native Windows installation.** This is a fundamental architectural constraint - bench is explicitly designed for Unix-like (*nix) systems only.
>
> From the official Frappe documentation:
> > *"Bench is a command-line utility that helps you to install, update, and manage multiple sites for Frappe applications on *nix systems."*

### What This Means For You

The standard Frappe installation commands (`bench init`, `bench get-app`, `bench new-site`, `bench start`) **will not work** on native Windows. This guide provides two alternative approaches:

| Approach | WSL Required? | Difficulty | Support Level | Recommended? |
|----------|---------------|------------|---------------|--------------|
| **Docker Desktop** | Yes (WSL2 backend) | Medium | ✅ Officially Supported | **YES** |
| **Manual Installation** | No | Very High | ❌ Unsupported/Experimental | **NO** |

### ⚡ Choose Your Path

Before continuing, you must decide which approach to take:

#### Option 1: Docker Desktop (RECOMMENDED ✅)

- **Requires WSL2** to be installed (runs invisibly in background)
- Full `bench` CLI functionality inside container
- Official support from Frappe team
- Isolated Linux environment - no Windows compatibility issues
- **Best choice for most users**

➡️ [Jump to Docker Desktop Approach](#approach-a-docker-desktop-recommended)

#### Option 2: Manual Native Installation (EXPERIMENTAL ⚠️)

- **No WSL/Docker required** - truly native Windows
- **HIGH FAILURE RISK** with v16 beta software
- No bench CLI - all management must be done manually
- No official support - community help unavailable
- Uses Memurai instead of Redis
- Requires Visual Studio Build Tools for Python packages
- **Only attempt if Docker/WSL2 is absolutely impossible**

➡️ [Jump to Manual Installation Approach](#approach-b-manual-native-installation-experimental)

---

## Table of Contents

- [Critical Platform Constraint](#️-critical-platform-constraint)
- [System Requirements](#system-requirements)
  - [Hardware Requirements](#hardware-requirements)
  - [Software Prerequisites](#software-prerequisites)
  - [Required Software Versions](#required-software-versions)
  - [Network Requirements](#network-requirements)
- [Approach A: Docker Desktop (RECOMMENDED)](#approach-a-docker-desktop-recommended)
  - [Docker Prerequisites](#docker-prerequisites)
  - [Docker Desktop Installation](#docker-desktop-installation)
  - [frappe_docker Setup](#frappe_docker-setup)
  - [App Installation (ERPNext, Healthcare)](#app-installation-erpnext-healthcare)
- [Approach B: Manual Native Installation (EXPERIMENTAL)](#approach-b-manual-native-installation-experimental)
  - [Dependency Installation](#dependency-installation)
  - [MariaDB Installation & Configuration](#mariadb-installation--configuration)
  - [Memurai (Redis Alternative) Setup](#memurai-redis-alternative-setup)
  - [Frappe Framework Manual Setup](#frappe-framework-manual-setup)
- [Troubleshooting](#troubleshooting)
- [Verification Checklist](#verification-checklist)
- [Quick Reference](#quick-reference)
- [Additional Resources](#additional-resources)

---

## System Requirements

### Hardware Requirements

| Resource | Minimum | Recommended | Notes |
|----------|---------|-------------|-------|
| **CPU** | 2 cores | 4+ cores | Modern 64-bit processor required |
| **RAM** | 8 GB | 16 GB | Docker approach needs more RAM |
| **Disk Space** | 50 GB free | 100 GB free | SSD strongly recommended |
| **Architecture** | x64 (64-bit) | x64 (64-bit) | ARM64 not tested |

### Software Prerequisites

| Requirement | Details |
|-------------|---------|
| **Operating System** | Windows 10 (64-bit), version 1903 or higher |
| **Windows Updates** | All security updates installed |
| **Administrator Access** | Required for service installation |
| **Internet Connection** | Required for downloads and Git operations |

### Required Software Versions

The following software must be installed for Frappe v16 compatibility:

| Software | Version | Purpose | Download Source |
|----------|---------|---------|-----------------|
| **Python** | 3.11 or 3.12 (minimum 3.10) | Frappe backend runtime | [python.org](https://www.python.org/downloads/) |
| **Node.js** | 18.x (STRICT - not 20.x) | Frontend build tools | [nodejs.org](https://nodejs.org/) |
| **MariaDB** | 10.11.x LTS | Database server | [mariadb.org](https://mariadb.org/download/) |
| **Memurai** | Latest (Developer Edition) | Redis alternative for Windows | [memurai.com](https://www.memurai.com/get-memurai) |
| **Git** | Latest | Version control | [git-scm.com](https://git-scm.com/download/win) |
| **Yarn** | 1.x (Classic) | JavaScript package manager | `npm install -g yarn` |
| **wkhtmltopdf** | 0.12.6 (stable) | PDF generation | [wkhtmltopdf.org](https://wkhtmltopdf.org/downloads.html) |
| **VS Build Tools** | Latest | C++ compilation for Python packages | [visualstudio.microsoft.com](https://visualstudio.microsoft.com/visual-cpp-build-tools/) |

> **⚠️ Node.js Version Warning:** Frappe v16 requires Node.js **18.x**. Versions 20.x or higher may cause compatibility issues. Use [nvm-windows](https://github.com/coreybutler/nvm-windows) to manage multiple Node versions.

### Network Requirements

The following ports must be available (not in use by other applications):

| Port | Service | Purpose |
|------|---------|---------|
| 8000 | Frappe | Development web server |
| 3306 | MariaDB | Database connections |
| 6379 | Memurai (Redis) | Cache and queue |
| 9000 | Frappe (Socketio) | Real-time updates |

To check if a port is in use, run in PowerShell:

```powershell
# Check if port 8000 is in use
Get-NetTCPConnection -LocalPort 8000 -ErrorAction SilentlyContinue
```

---

## Approach A: Docker Desktop (RECOMMENDED)

> **Note:** This section will be completed in subtask-2-1, subtask-2-2, and subtask-2-3.

### Docker Prerequisites

*Coming soon*

### Docker Desktop Installation

*Coming soon*

### frappe_docker Setup

*Coming soon*

### App Installation (ERPNext, Healthcare)

*Coming soon*

---

## Approach B: Manual Native Installation (EXPERIMENTAL)

> ⚠️ **WARNING: EXPERIMENTAL AND UNSUPPORTED**
>
> This approach is **NOT recommended** and has a **very high failure risk** with Frappe v16 beta software. The Frappe bench CLI is architecturally incompatible with Windows.
>
> **Only attempt this if Docker/WSL2 is absolutely not an option for your environment.**
>
> - ❌ No official support from Frappe team
> - ❌ No community help available
> - ❌ No standard `bench` commands will work
> - ❌ All updates and migrations must be done manually
> - ❌ Unknown compatibility issues with v16 beta

### Dependency Installation

> **Note:** This section will be completed in subtask-3-1.

*Coming soon*

### MariaDB Installation & Configuration

> **Note:** This section will be completed in subtask-3-2.

*Coming soon*

### Memurai (Redis Alternative) Setup

> **Note:** This section will be completed in subtask-3-3.

*Coming soon*

### Frappe Framework Manual Setup

> **Note:** This section will be completed in subtask-3-4.

*Coming soon*

---

## Troubleshooting

> **Note:** This section will be completed in subtask-6-1.

*Coming soon*

---

## Verification Checklist

> **Note:** This section will be completed in subtask-6-2.

*Coming soon*

---

## Quick Reference

> **Note:** This section will be completed in subtask-6-3.

*Coming soon*

---

## Additional Resources

### Official Documentation

- [Frappe Framework Documentation](https://frappeframework.com/docs)
- [ERPNext Documentation](https://docs.erpnext.com/)
- [Frappe Docker Repository](https://github.com/frappe/frappe_docker)
- [Healthcare (Marley) Repository](https://github.com/earthians/marley)

### Community Support

- [Frappe Forum](https://discuss.frappe.io/)
- [ERPNext Community](https://discuss.erpnext.com/)
- [GitHub Issues - Frappe](https://github.com/frappe/frappe/issues)
- [GitHub Issues - ERPNext](https://github.com/frappe/erpnext/issues)

### Windows-Specific Resources

- [Memurai Documentation](https://docs.memurai.com/)
- [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- [nvm-windows](https://github.com/coreybutler/nvm-windows) - Node version manager for Windows

---

## Service URLs (After Successful Setup)

| Service | URL | Purpose |
|---------|-----|---------|
| Frappe Development Server | http://localhost:8000 | Main web interface |
| MariaDB | localhost:3306 | Database (internal) |
| Memurai (Redis) | localhost:6379 | Cache (internal) |

### Default Credentials

| Account | Username | Password | Notes |
|---------|----------|----------|-------|
| Frappe Admin | `Administrator` | Set during setup | Change after first login |
| MariaDB Root | `root` | Set during installation | Required for site creation |

---

*This guide is specifically designed for Windows 10 development environments. For production deployments, Linux-based servers are strongly recommended.*
