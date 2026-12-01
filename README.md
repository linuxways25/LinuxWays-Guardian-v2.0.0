LinuxWays Guardian
Detect. Protect. Respond. Recover.
Universal Linux Security Intelligence & System Protection Platform — 27-Layer Architecture

Designed, Developed & Architected by Atif Ahmed — Platform Architect
LinuxWays | Minimal. Fast. Yours.

Overview
LinuxWays Guardian is an independent, distribution-agnostic, offline-first Linux security intelligence platform built around one unified 27-layer security engine with two full interfaces:

Guardian GUI (guardian-gui) — Enterprise-grade dark security dashboard with all 20 operational views, real-time scan execution, risk scoring, and report export.

Guardian CLI (guardian) — Headless-ready command-line and automation interface with JSON/human output, configurable profiles, machine-readable exit codes, and CI/CD support.

Key Guarantees

Zero External Dependencies: Core engine, CLI, and GUI run on Python 3.9+ standard library alone—no mandatory AUR, pip, Docker, cloud account, or internet connection.
Read-Only by Default: Never silently modifies firewall rules, kernel parameters, SSH configs, or system files.
Evidence-First, Zero Fabrication: Every finding cites real host evidence (/proc, /sys, /etc, package DBs, sockets). No simulated vulnerabilities or synthetic scores.
Distribution-Aware: Dynamically detects Arch Linux, LinuxWays Core, CachyOS, Manjaro, Ubuntu, Debian, Linux Mint, Pop!_OS, Fedora, RHEL, Rocky Linux, AlmaLinux, openSUSE, and SUSE Linux Enterprise.

Quick Start

Run Standalone CLI (No Installation Required)
./bin/guardian --version
./bin/guardian system scan
./bin/guardian security audit --json
./bin/guardian risk report

Launch Guardian GUI Dashboard
./bin/guardian-gui
Install System-Wide or User-Local
./packaging/install.sh --user

Run Automated Test Suite & Benchmark
python3 -m unittest discover -s tests -v
python3 scripts/benchmark.py

Documentation
Architecture Specification
Security Threat Model
Dependency Analysis
Installation & Uninstallation Guide
User Guide (CLI & GUI)
Developer & Plugin Guide
Compatibility & Test Report