LinuxWays Guardian

Universal Linux Security Intelligence & System Protection Platform

Detect. Protect. Respond. Recover.

""Architecture" (https://img.shields.io/badge/Architecture-27--Layer-38BDF8?style=flat-square)" (#-27-layer-security-architecture)
""Platform" (https://img.shields.io/badge/Platform-Linux-86EFAC?style=flat-square)" (#-supported-linux-distributions)
""Interface" (https://img.shields.io/badge/Interface-CLI%20%7C%20GUI-38BDF8?style=flat-square)" (#-interfaces)
""Python" (https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square)" (#-requirements)
""Mode" (https://img.shields.io/badge/Operation-Offline--First-86EFAC?style=flat-square)" (#-core-security-principles)

LinuxWays Guardian is an independent, distribution-agnostic, offline-first Linux security intelligence and system protection platform engineered around a unified 27-Layer Security Architecture.

Designed for Linux administrators, security engineers, infrastructure professionals, developers, and enterprise environments, Guardian provides comprehensive host security visibility through two integrated interfaces: a graphical security dashboard and a powerful command-line engine.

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
- "Testing & Benchmarking" (#-testing--benchmarking)
- "Documentation" (#-documentation)
- "Security & Responsible Use" (#-security--responsible-use)
- "Project Philosophy" (#-project-philosophy)
- "Roadmap" (#-roadmap)
- "License" (#-license)
- "Acknowledgements" (#-acknowledgements)

---

Overview

LinuxWays Guardian brings multiple Linux security inspection and system protection capabilities into one unified platform.

Rather than relying on isolated security utilities, Guardian organizes its security intelligence into a structured 27-layer architecture designed to provide visibility across the operating system, system configuration, network exposure, access controls, runtime environment, and security posture.

Project Highlights

- 27-Layer Security Architecture: A unified framework for multi-dimensional Linux security inspection.
- Dual Interface: Fully integrated CLI and GUI experiences.
- Distribution-Agnostic: Designed to support multiple Linux distributions.
- Offline-First: Core security inspection operates locally without requiring cloud connectivity.
- Evidence-Driven: Security findings are based on observable host information.
- Read-Only by Default: Security inspections do not silently modify system configurations.
- Automation Ready: Structured JSON output and machine-readable exit codes.
- Enterprise-Oriented: Designed with extensibility, operational visibility, and maintainability in mind.

Project Vision

Our objective is to build a unified Linux security intelligence platform that helps administrators and security professionals understand, assess, monitor, and improve Linux system security.

LinuxWays Guardian aims to make advanced Linux security inspection more accessible across distributions while maintaining transparency, operational control, and evidence-based reporting.

27-Layer Security Architecture

At the heart of LinuxWays Guardian is its unified 27-layer security architecture.

The architecture provides a structured approach to examining different security dimensions of a Linux system.

Its design emphasizes:

- Layered security inspection.
- Host-level evidence collection.
- Risk identification and prioritization.
- Configuration and exposure assessment.
- Cross-distribution compatibility.
- Consistent reporting.
- Extensible security intelligence.

Each layer contributes to the overall security assessment framework.

«The 27-layer designation represents the platform's architectural organization. It does not imply that a system is automatically protected against every threat or that 27 independent security boundaries exist.»

Core Capabilities

Capability| Description
System Security| Inspect operating system security posture
Configuration Audit| Examine relevant system configurations
Network Security| Identify network exposure and security concerns
Access Control| Inspect users, groups, and permissions
Runtime Inspection| Examine processes and running services
Kernel Security| Assess observable kernel security settings
Package Intelligence| Inspect installed package information
Risk Assessment| Identify and prioritize security findings
Security Reporting| Generate human-readable and JSON reports
Automation| Support scripts and CI/CD workflows

Actual capabilities depend on the implemented security modules and the permissions available to the executing user.

Interfaces

LinuxWays Guardian provides two integrated interfaces powered by the same security engine.

1. Guardian GUI — Graphical Security Dashboard

The graphical interface provides an organized security operations experience.

Key interface capabilities include:

- Enterprise-oriented dark dashboard.
- 20 operational views.
- Real-time scan execution.
- Security findings and risk scoring.
- System security overview.
- Detailed inspection results.
- Report generation and export.
- Centralized navigation.

Executable: "guardian-gui"

2. Guardian CLI — Command-Line Security Engine

The command-line interface provides direct access to Guardian's security inspection and automation capabilities.

Key capabilities include:

- Headless execution.
- Human-readable output.
- Structured JSON reporting.
- Configurable security profiles.
- Machine-readable exit codes.
- Script integration.
- CI/CD compatibility.
- Administrative workflows.

Executable: "guardian"

Both interfaces use the same underlying security intelligence engine to maintain consistency between graphical and automated operations.

Core Security Principles

1. Offline-First Architecture

Guardian is designed to execute its core inspection capabilities locally without requiring an external cloud service or mandatory internet connectivity.

2. Read-Only by Default

Guardian does not silently modify:

- Firewall rules.
- Kernel parameters.
- SSH configurations.
- System security policies.
- Critical operating system files.

Any future remediation functionality should require explicit authorization.

3. Evidence-First Security Intelligence

Security findings should be traceable to observable host evidence, including:

- "/proc"
- "/sys"
- "/etc"
- System service information.
- Network socket information.
- Installed package databases.

Guardian prioritizes verifiable evidence over fabricated vulnerabilities, simulated findings, or unsupported security claims.

4. Distribution Awareness

Guardian identifies the host distribution and adapts its inspection logic to the available operating system environment.

5. Minimal Dependency Philosophy

The core engine, CLI, and GUI are designed to use Python 3.9+ standard-library components without mandatory third-party Python packages.

No mandatory AUR packages, pip installations, Docker infrastructure, cloud accounts, or internet connections are required for core operation.

Supported Linux Distributions

Guardian is designed for cross-distribution compatibility.

Distribution Family| Target Distributions
Arch Linux| Arch Linux, LinuxWays Core
Arch-Based| CachyOS, Manjaro
Debian-Based| Debian, Ubuntu, Linux Mint, Pop!_OS
Fedora-Based| Fedora
Enterprise Linux| RHEL, Rocky Linux, AlmaLinux
SUSE-Based| openSUSE, SUSE Linux Enterprise

Compatibility depends on distribution-specific system interfaces, available utilities, package databases, and testing coverage.

System Requirements

Component| Requirement
Operating System| Supported Linux distribution
Architecture| x86_64 (subject to package support)
Python| Python 3.9 or newer
CLI| Python standard library
GUI| Supported graphical environment
Internet| Not required for core offline inspection
Privileges| User-level access; elevated privileges where necessary

Quick Start

Clone the repository:

git clone https://github.com/linuxways25/LinuxWays-Guardian-2.0.0.git
cd LinuxWays-Guardian-2.0.0

Run Guardian CLI

No installation is required for standalone execution.

./bin/guardian --version

Run a system scan:

./bin/guardian system scan

Perform a security audit:

./bin/guardian security audit --json

Generate a risk report:

./bin/guardian risk report

Launch Guardian GUI

./bin/guardian-gui

Installation

User-Local Installation

Install Guardian for the current user:

./packaging/install.sh --user

System-Wide Installation

For system-wide installation, consult the installation documentation and available installer options.

«Always review installation scripts before executing them with elevated privileges.»

Testing & Benchmarking

LinuxWays Guardian includes an automated testing and benchmarking workflow.

Run the Test Suite

python3 -m unittest discover -s tests -v

Run Performance Benchmarks

python3 scripts/benchmark.py

Testing should cover:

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

Document| Description
"Architecture Specification" (docs/ARCHITECTURE.md)| System architecture and 27-layer design
"Security Threat Model" (docs/THREAT_MODEL.md)| Threat assumptions, security boundaries, and limitations
"Dependency Analysis" (docs/DEPENDENCY_ANALYSIS.md)| Runtime dependencies and architectural decisions
"Installation & Uninstallation" (docs/INSTALLATION.md)| Installation and removal procedures
"User Guide" (docs/USER_GUIDE.md)| CLI and GUI usage instructions
"Developer & Plugin Guide" (docs/DEVELOPER_GUIDE.md)| Development, extensions, and plugin integration
"Compatibility & Test Report" (docs/COMPATIBILITY_REPORT.md)| Distribution support and test results

Security & Responsible Use

LinuxWays Guardian is intended for legitimate system administration, security assessment, infrastructure auditing, and defensive security operations.

Users are responsible for:

- Obtaining appropriate authorization before assessing systems.
- Reviewing findings before applying security changes.
- Maintaining backups of critical configurations.
- Understanding the limitations of automated security assessments.
- Validating results within their operational environment.

Guardian is a security intelligence and assessment platform, not a guarantee of complete system protection.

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

Our objective is to build practical Linux security infrastructure that respects the flexibility and diversity of the Linux ecosystem.

Roadmap

The project focuses on continued engineering improvements across:

- 27-layer architecture maturity.
- Expanded Linux distribution compatibility.
- Security inspection accuracy.
- GUI and CLI consistency.
- Performance optimization.
- Testing and validation.
- Developer extensibility.
- Documentation and release engineering.

Future capabilities will be introduced through documented releases and validated implementation milestones.

License

See the repository's "LICENSE" file for licensing terms.

Acknowledgements

Developed as part of the LinuxWays open-source ecosystem.

Project: LinuxWays Guardian
Architecture: 27-Layer Security Architecture
Interfaces: CLI & GUI
Platform: Linux
Architect: Atif Ahmed — Platform Architect
Organization: LinuxWays

---

LinuxWays

Minimal. Fast. Yours.

Building practical Linux infrastructure, security intelligence, and open-source technology.

Detect. Protect. Respond. Recover.