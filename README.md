# LinuxWays Guardian

Universal Linux Security Intelligence & System Protection Platform

Detect. Protect. Respond. Recover.

<p align="center">
  <strong>27-Layer Security Architecture</strong><br>
  Distribution-Agnostic · Offline-First · CLI & GUI
</p><p align="center">
  <img src="https://img.shields.io/badge/Architecture-27--Layer-38BDF8?style=for-the-badge" alt="27-Layer Architecture">
  <img src="https://img.shields.io/badge/Platform-Linux-86EFAC?style=for-the-badge" alt="Linux">
  <img src="https://img.shields.io/badge/Interfaces-CLI%20%7C%20GUI-38BDF8?style=for-the-badge" alt="CLI and GUI">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/Mode-Offline--First-86EFAC?style=for-the-badge" alt="Offline First">
</p>LinuxWays Guardian is an independent, distribution-agnostic, offline-first Linux security intelligence and system protection platform built around a unified 27-Layer Security Architecture.

Designed for Linux administrators, security engineers, infrastructure professionals, developers, and enterprise environments, Guardian provides comprehensive host security visibility through two integrated interfaces: an enterprise-oriented graphical dashboard and a powerful command-line security engine.

Designed, Developed & Architected by Atif Ahmed — Platform Architect

LinuxWays | Minimal. Fast. Yours.

---

Table of Contents

- "Overview" (#-overview)
- "Project Vision" (#-project-vision)
- "27-Layer Security Architecture" (#-27-layer-security-architecture)
- "Core Capabilities" (#-core-capabilities)
- "Interfaces" (#-interfaces)
- "Core Security Principles" (#-core-security-principles)
- "Supported Linux Distributions" (#-supported-linux-distributions)
- "System Requirements" (#-system-requirements)
- "Quick Start" (#-quick-start)
- "Installation" (#-installation)
- "Testing and Benchmarking" (#-testing-and-benchmarking)
- "Documentation" (#-documentation)
- "Security and Responsible Use" (#-security-and-responsible-use)
- "Project Philosophy" (#-project-philosophy)
- "Roadmap" (#-roadmap)
- "License" (#-license)
- "Acknowledgements" (#-acknowledgements)

---

Overview

LinuxWays Guardian brings multiple Linux security inspection and system protection capabilities into one unified platform.

Its architecture organizes security intelligence into 27 layers, providing a structured approach to examining different security dimensions of Linux systems, including operating system configurations, network exposure, access controls, running services, runtime environments, and overall security posture.

Key Highlights

- 27-Layer Security Architecture: Unified framework for multi-dimensional Linux security inspection.
- Dual Interface: Fully integrated graphical and command-line experiences.
- Distribution-Agnostic: Designed for compatibility across major Linux distributions.
- Offline-First: Core security inspection operates locally without mandatory cloud connectivity.
- Evidence-Driven: Findings are based on observable host information.
- Read-Only by Default: No silent modification of critical system configurations.
- Automation Ready: JSON output, configurable profiles, and machine-readable exit codes.
- Enterprise-Oriented: Designed with extensibility, operational visibility, and maintainability in mind.
- Minimal Dependencies: Core functionality is designed around Python's standard library.

Project Vision

Our vision is to develop a unified Linux security intelligence platform that enables administrators and security professionals to understand, assess, monitor, and improve Linux system security.

LinuxWays Guardian aims to deliver:

- Consistent security inspection across Linux distributions.
- Evidence-based security intelligence.
- Centralized host security visibility.
- Transparent risk identification and reporting.
- Automation-friendly security workflows.
- A modular and extensible security architecture.

Our long-term objective is to contribute practical, independent, and distribution-agnostic security technology to the Linux ecosystem.

27-Layer Security Architecture

At the heart of LinuxWays Guardian is its unified 27-Layer Security Architecture.

The architecture provides a structured framework for examining multiple security dimensions of a Linux operating system.

Architectural Objectives

1. Layered security inspection.
2. Host-level evidence collection.
3. System configuration assessment.
4. Security exposure identification.
5. Risk analysis and prioritization.
6. Cross-distribution compatibility.
7. Consistent security reporting.
8. Modular extensibility.

Each layer contributes to the platform's overall security assessment capabilities.

«The 27-layer designation describes the platform's architectural organization. It does not imply 27 independent security boundaries or guarantee protection against every threat.»

Core Capabilities

Security Domain| Description
System Security| Inspect operating system security posture
Configuration Audit| Examine relevant system configurations
Network Security| Identify network exposure and security concerns
Access Control| Inspect users, groups, and permissions
Runtime Inspection| Examine running processes and services
Kernel Security| Assess observable kernel security settings
Package Intelligence| Inspect installed package information
Risk Assessment| Identify and prioritize security findings
Security Reporting| Generate human-readable and JSON reports
Automation| Support scripts and CI/CD workflows

Available capabilities depend on the implemented security modules and the permissions available to the executing user.

Interfaces

LinuxWays Guardian provides two integrated interfaces powered by the same underlying security intelligence engine.

1. Guardian GUI — Graphical Security Dashboard

An enterprise-oriented graphical interface designed to provide centralized security visibility and operational control.

Key Features:

- Modern dark security dashboard.
- 20 operational views.
- Real-time scan execution.
- Security findings and risk scoring.
- System security overview.
- Detailed inspection results.
- Security report generation and export.
- Centralized navigation and monitoring.

Executable:

./bin/guardian-gui

2. Guardian CLI — Command-Line Security Engine

A powerful command-line interface designed for administrators, automation workflows, headless environments, and security engineering operations.

Key Features:

- Headless execution.
- Human-readable output.
- Structured JSON reporting.
- Configurable security profiles.
- Machine-readable exit codes.
- Shell script integration.
- CI/CD compatibility.
- Administrative security workflows.

Executable:

./bin/guardian

Both interfaces use the same underlying security engine to maintain consistency between graphical and automated operations.

Core Security Principles

1. Offline-First Architecture

Guardian is designed to execute its core security inspection capabilities locally without requiring mandatory cloud services, external accounts, or internet connectivity.

2. Read-Only by Default

Guardian does not silently modify critical operating system configurations, including:

- Firewall rules.
- Kernel parameters.
- SSH configurations.
- System security policies.
- Critical operating system files.

Any remediation functionality should require explicit user authorization.

3. Evidence-First Security Intelligence

Security findings are based on observable host evidence rather than fabricated vulnerabilities, simulated findings, or unsupported security claims.

Relevant evidence sources include:

- "/proc"
- "/sys"
- "/etc"
- System service information.
- Network socket information.
- Installed package databases.

4. Distribution Awareness

Guardian dynamically identifies the host distribution and adapts its inspection logic to the available operating system environment.

5. Minimal Dependency Philosophy

The core engine, CLI, and GUI are designed around Python 3.9+ standard-library components without mandatory third-party Python packages.

No mandatory AUR packages, pip installations, Docker infrastructure, cloud accounts, or internet connectivity are required for core operation.

Supported Linux Distributions

LinuxWays Guardian is designed for compatibility across major Linux distribution families.

Distribution Family| Supported Target Distributions
Arch Linux| Arch Linux, LinuxWays Core
Arch-Based| CachyOS, Manjaro
Debian-Based| Debian, Ubuntu, Linux Mint, Pop!_OS
Fedora-Based| Fedora
Enterprise Linux| RHEL, Rocky Linux, AlmaLinux
SUSE-Based| openSUSE, SUSE Linux Enterprise

Compatibility depends on distribution-specific interfaces, available system utilities, package databases, and testing coverage.

System Requirements

Component| Requirement
Operating System| Supported Linux distribution
Architecture| x86_64
Python| Python 3.9 or newer
CLI| Python standard library
GUI| Supported graphical environment
Internet| Not required for core offline inspection
Privileges| User-level access; elevated privileges where necessary

Quick Start

Clone the Repository

git clone https://github.com/linuxways25/LinuxWays-Guardian-2.0.0.git
cd LinuxWays-Guardian-2.0.0

Check Guardian Version

./bin/guardian --version

Run a System Scan

./bin/guardian system scan

Perform a Security Audit

./bin/guardian security audit --json

Generate a Risk Report

./bin/guardian risk report

Launch Guardian GUI

./bin/guardian-gui

Installation

User-Local Installation

Install LinuxWays Guardian for the current user:

./packaging/install.sh --user

Standalone Execution

Guardian CLI can be executed directly from the repository without performing a system-wide installation.

./bin/guardian system scan

For additional installation and removal instructions, refer to:

"Installation and Uninstallation Guide" (docs/INSTALLATION.md)

Testing and Benchmarking

LinuxWays Guardian includes an automated testing and benchmarking workflow.

Run Automated Tests

python3 -m unittest discover -s tests -v

Run Performance Benchmarks

python3 scripts/benchmark.py

Testing Objectives

- Security inspection accuracy.
- CLI functionality.
- GUI integration.
- Distribution detection.
- JSON output validation.
- Permission handling.
- Error handling.
- Cross-distribution compatibility.
- Performance and resource utilization.

Documentation

Detailed technical documentation is maintained in the "docs/" directory.

Documentation| Description
"Architecture Specification" (docs/ARCHITECTURE.md)| System architecture and 27-layer design
"Security Threat Model" (docs/THREAT_MODEL.md)| Threat assumptions, security boundaries, and limitations
"Dependency Analysis" (docs/DEPENDENCY_ANALYSIS.md)| Runtime dependencies and architectural decisions
"Installation and Uninstallation" (docs/INSTALLATION.md)| Installation and removal procedures
"User Guide" (docs/USER_GUIDE.md)| CLI and GUI usage instructions
"Developer and Plugin Guide" (docs/DEVELOPER_GUIDE.md)| Development, extensions, and plugin integration
"Compatibility and Test Report" (docs/COMPATIBILITY_REPORT.md)| Distribution support and test results

Security and Responsible Use

LinuxWays Guardian is intended for legitimate system administration, defensive security operations, infrastructure auditing, and authorized security assessments.

Users are responsible for:

- Obtaining appropriate authorization before assessing systems.
- Reviewing security findings before applying changes.
- Maintaining backups of critical configurations.
- Understanding the limitations of automated security assessments.
- Validating results within their operational environment.

LinuxWays Guardian is a security intelligence and assessment platform, not a guarantee of complete system protection.

Project Philosophy

Minimal. Fast. Yours.

LinuxWays Guardian follows the LinuxWays engineering philosophy:

- Minimal dependencies.
- Transparent security operations.
- Distribution independence.
- Offline-first functionality.
- Modular architecture.
- Evidence-based intelligence.
- User-controlled system operations.
- Long-term maintainability.

We believe Linux security technology should remain transparent, adaptable, and accessible across the Linux ecosystem.

Roadmap

Continued development focuses on:

- 27-layer architecture maturity.
- Expanded Linux distribution compatibility.
- Improved security inspection accuracy.
- GUI and CLI consistency.
- Performance optimization.
- Comprehensive testing and validation.
- Developer extensibility.
- Documentation improvements.
- Release engineering and packaging.

Future capabilities will be introduced through documented releases and validated implementation milestones.

License

LinuxWays Guardian is developed as part of the LinuxWays open-source ecosystem.

See the repository's "LICENSE" file for the applicable licensing terms.

Acknowledgements

LinuxWays Guardian is independently designed and developed as part of the LinuxWays ecosystem.

Project Information| Details
Project| LinuxWays Guardian
Architecture| 27-Layer Security Architecture
Platform| Linux
Interfaces| CLI and GUI
Development Language| Python
Operating Model| Offline-First
Architect| Atif Ahmed
Professional Title| Platform Architect
Organization| LinuxWays

---

<p align="center">
  <strong>LINUXWAYS</strong><br>
  <em>Minimal. Fast. Yours.</em>
  <br><br>
  <strong>Detect. Protect. Respond. Recover.</strong>
  <br>
  Building practical Linux infrastructure, security intelligence, and open-source technology.
</p>