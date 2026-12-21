# Awesome Red Teaming [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](#license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

A curated, community-driven list of the **modern AI & agentic red teaming platforms**, **offensive MCP servers**, **battle-tested classic security tools**, **LLM/AI adversarial testing frameworks**, **certifications**, and **learning resources** security practitioners use today.

> [!IMPORTANT]
> **Responsible Use Only:** All tools, techniques, and resources listed in this repository are strictly for authorized penetration testing, red team engagements, purple team exercises, defensive research, and education. Never test systems without explicit written permission.

---

## Legend

Tags help you filter tools at a glance:

- `OSS` — Open-source (check repo for exact license)
- `Freemium` — Free community tier with paid pro/enterprise features
- `Commercial` — Paid/proprietary platform
- `AI-Agent` — Autonomous or semi-autonomous LLM-driven workflow
- `MCP` — Model Context Protocol server or client integration
- `Self-Hosted` — Runs locally or on your own infrastructure
- `CI-Ready` — Designed to run in CI/CD pipelines (GitHub Actions, GitLab CI, etc.)

---

## Table of Contents

- [Quick Start: Starter Stacks by Role](#quick-start-starter-stacks-by-role)
- [Part 1: Modern AI & Agentic Red Teaming](#part-1-modern-ai--agentic-red-teaming)
  - [Quick Comparison: Top Open-Source AI Pentest Agents](#quick-comparison-top-open-source-ai-pentest-agents)
  - [Autonomous AI Pentesting & Red Team Agents](#autonomous-ai-pentesting--red-team-agents)
  - [Offensive MCP Servers & AI-Tool Bridges](#offensive-mcp-servers--ai-tool-bridges)
  - [Commercial Autonomous Pentesting & BAS Platforms](#commercial-autonomous-pentesting--bas-platforms)
  - [Detecting Autonomous Attack Agents (Purple Team)](#detecting-autonomous-attack-agents-purple-team)
- [Part 2: Awesome Classic Offensive & Red Teaming Tools](#part-2-awesome-classic-offensive--red-teaming-tools)
  - [Web Application & API Testing](#web-application--api-testing)
  - [Reconnaissance, OSINT & Secret Hunting](#reconnaissance-osint--secret-hunting)
  - [Wordlists, Passwords & Credential Attacks](#wordlists-passwords--credential-attacks)
  - [Exploitation, C2 & Adversary Emulation](#exploitation-c2--adversary-emulation)
  - [BOFs, Payloads & Defense Evasion](#bofs-payloads--defense-evasion)
  - [Active Directory & Internal Network](#active-directory--internal-network)
  - [Pivoting, Tunneling & Post-Exploitation](#pivoting-tunneling--post-exploitation)
  - [Cloud, Identity & Kubernetes Red Teaming](#cloud-identity--kubernetes-red-teaming)
  - [CI/CD & Code Auditing](#cicd--code-auditing)
  - [Social Engineering & Phishing Simulation](#social-engineering--phishing-simulation)
  - [Mobile, Binary & Reverse Engineering](#mobile-binary--reverse-engineering)
  - [Wireless, Hardware & Physical Red Teaming](#wireless-hardware--physical-red-teaming)
  - [Attack Environments & Distributions](#attack-environments--distributions)
  - [Reporting & Engagement Management](#reporting--engagement-management)
- [Part 3: Red Teaming AI, LLMs & Agentic Systems](#part-3-red-teaming-ai-llms--agentic-systems)
- [Part 4: Certifications & Training](#part-4-certifications--training)
  - [Certification Progression Roadmap](#certification-progression-roadmap)
  - [Certification Matrix at a Glance](#certification-matrix-at-a-glance)
  - [Pentesting & Foundations](#pentesting--foundations)
  - [Red Team Operations, Active Directory & Evasion](#red-team-operations-active-directory--evasion)
  - [Web, Exploit Development & Cloud Red Teaming](#web-exploit-development--cloud-red-teaming)
  - [AI & LLM Red Teaming Certifications](#ai--llm-red-teaming-certifications)
  - [Specialized Courses & Academies](#specialized-courses--academies)
- [Part 5: Community Resources, Labs & Frameworks](#part-5-community-resources-labs--frameworks)
  - [Methodologies & Taxonomies](#methodologies--taxonomies)
  - [Exploit Databases & Vulnerability Feeds](#exploit-databases--vulnerability-feeds)
  - [Knowledge Bases & Cheat Sheets](#knowledge-bases--cheat-sheets)
  - [Labs, Practice Ranges & Benchmarks](#labs-practice-ranges--benchmarks)
  - [Bug Bounty Platforms](#bug-bounty-platforms)
  - [Books, Blogs, Podcasts & Communities](#books-blogs-podcasts--communities)
  - [Conferences](#conferences)
  - [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)
- [License](#license)

---

## Quick Start: Starter Stacks by Role

New to red teaming or spinning up a fresh workstation? Start with a focused stack before exploring the full catalog:

| Role | Core Daily Stack |
| :--- | :--- |
| **AppSec / AI Pentest Engineer** | [Burp Suite](https://portswigger.net/burp) (+ [Burp MCP](https://github.com/PortSwigger/mcp-server)), [Shannon](https://github.com/KeygraphHQ/shannon) or [OpenHack](https://github.com/openhackai/OpenHack), [Nuclei](https://github.com/projectdiscovery/nuclei), [Semgrep](https://github.com/semgrep/semgrep), [SysReptor](https://github.com/Syslifters/sysreptor) |
| **Bug Bounty Hunter** | [Caido](https://caido.io/) or [Burp Suite](https://portswigger.net/burp), [Subfinder](https://github.com/projectdiscovery/subfinder) + [Httpx](https://github.com/projectdiscovery/httpx) + [Katana](https://github.com/projectdiscovery/katana), [ffuf](https://github.com/ffuf/ffuf), [Nuclei](https://github.com/projectdiscovery/nuclei), [SecLists](https://github.com/danielmiessler/SecLists) |
| **Internal / AD Red Teamer** | [Exegol](https://github.com/ThePorgs/Exegol), [Sliver](https://github.com/BishopFox/sliver) or [AdaptixC2](https://github.com/Adaptix-Framework/AdaptixC2), [BloodHound CE](https://github.com/SpecterOps/BloodHound), [NetExec](https://github.com/Pennyw0rth/NetExec), [Certipy](https://github.com/ly4k/Certipy), [Ligolo-ng](https://github.com/nicocha30/ligolo-ng), [Ghostwriter](https://github.com/GhostManager/Ghostwriter) |
| **AI & LLM Red Teamer** | [Promptfoo](https://github.com/promptfoo/promptfoo), [PyRIT](https://github.com/microsoft/PyRIT), [Garak](https://github.com/NVIDIA/garak), [DeepTeam](https://github.com/confident-ai/deepteam), [Snyk Agent Scan](https://github.com/snyk/agent-scan), [MITRE ATLAS](https://atlas.mitre.org/) |

---

## Part 1: Modern AI & Agentic Red Teaming

Tools that leverage LLMs, multi-agent orchestration, and tool-calling protocols to automate reconnaissance, vulnerability discovery, exploit verification, and reporting.

### Quick Comparison: Top Open-Source AI Pentest Agents

| Tool | Approach | Primary Target | Proof-of-Concept Verification | Deployment | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [**ARTEX** (Community Forks)](https://github.com/baarai/artex) | Multi-agent planner + graph state + approval gates | Web apps, APIs, cloud & network | Captured HTTP traffic & receipts | Self-hosted (Docker / Go + Next.js) | OSS forks |
| [**OpenHack**](https://github.com/openhackai/OpenHack) | Local code scanner + Docker black-box pentester | Source code & running web apps | Separate verification agent + PoC | Local CLI & browser dashboard | AGPL-3.0 |
| [**Hadrian OpenHack**](https://github.com/hadriansecurity/openhack) | File-based whitebox workspace for coding harnesses | Source repositories | Scenario-first triage checkpoints | Claude Code / Codex / Cursor | MIT |
| [**Strix**](https://github.com/usestrix/strix) | Autonomous multi-agent hackers + HTTP proxy | Web apps, APIs, local repos | Dynamic exploit PoC validation | CLI & sandboxed Docker | Apache-2.0 |
| [**Shannon**](https://github.com/KeygraphHQ/shannon) | White-box source-to-exploit pipeline | Web apps & APIs | Strict "no exploit, no report" | CLI, GitHub Actions, GitLab CI | AGPL-3.0 |
| [**PentAGI**](https://github.com/vxcontrol/pentagi) | Multi-agent orchestration over Kali toolset | Networks, web apps, infra | Real tool execution in sandbox | Self-hosted Docker stack | MIT |
| [**CAI**](https://github.com/aliasrobotics/CAI) | Modular 15+ specialized security agents | Red team, APT sim, CTF, robotics | Tool-backed agent execution | Local Python framework | Open-source *(archived)* |

> [!WARNING]
> **Operator Safety Checklist for Autonomous Pentest Agents:**
> 1. **Enforce scope at the network layer** (egress firewall or proxy allowlist), never relying solely on LLM system prompts to avoid hitting out-of-scope hosts.
> 2. **Run inside isolated sandboxes** (Docker / ephemeral VMs) and avoid mounting production source trees as writable unless intended.
> 3. **Set hard turn, rate, and API spend caps** before launching multi-agent runs.
> 4. **Keep credentials out of free-text prompts** where possible, and confirm whether your model provider offers Zero Data Retention (ZDR) for sensitive targets.
> 5. **Enable human approval gates** for destructive or state-changing exploitation phases.

### Autonomous AI Pentesting & Red Team Agents

- [ARTEX (baarai/artex)](https://github.com/baarai/artex) - Self-hosted, multi-agent LLM penetration testing platform with dual target/progress graphs, recorded HTTP evidence, scope rules, and approval gates *(active community fork after the original upstream went closed-source; see also [failsafe-security/artex](https://github.com/failsafe-security/artex) and [juliourena/artex](https://github.com/juliourena/artex))*. `OSS` `AI-Agent` `Self-Hosted`
- [AutoRedTeam-Orchestrator](https://github.com/Coff0xc/AutoRedTeam-Orchestrator) - Local MCP/AI attack-surface audit framework featuring authorized-engagement evidence gates. `OSS` `AI-Agent` `MCP`
- [CAI (Cybersecurity AI)](https://github.com/aliasrobotics/CAI) - Lightweight, extensible AI security framework by Alias Robotics featuring 15+ specialized agents across red teaming, APT simulation, forensics, and defense *(repository archived)*. `OSS` `AI-Agent` `Self-Hosted`
- [Cochise](https://github.com/andreashappe/cochise) - Lightweight LLM-driven autonomous assumed-breach penetration testing agent targeting Microsoft Active Directory networks. `OSS` `AI-Agent` `Self-Hosted`
- [CyberStrikeAI](https://github.com/cybersecua/CyberStrikeAI) - AI-native security testing platform integrating offensive toolchains with autonomous agent workflows. `OSS` `AI-Agent` `Self-Hosted`
- [Hadrian OpenHack](https://github.com/hadriansecurity/openhack) - Lightweight, file-based workspace for source-guided whitebox vulnerability research that runs inside Claude Code, Codex, or Cursor with human-approved phase transitions. `OSS` `AI-Agent` `Self-Hosted`
- [OpenHack](https://github.com/openhackai/OpenHack) - Local-first AI security scanner and external web app pentester running inside an isolated Docker sandbox with automated PoC reproduction and a local browser dashboard. `OSS` `AI-Agent` `Self-Hosted`
- [PentAGI](https://github.com/vxcontrol/pentagi) - Fully autonomous multi-agent penetration testing system coordinating real security tools inside isolated sandboxes with persistent knowledge graphs and reporting. `OSS` `AI-Agent` `Self-Hosted`
- [Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) - Multi-agent offensive swarm built to move past scanner alerts by verifying weaknesses with working proof-of-concept exploits. `OSS` `AI-Agent` `Self-Hosted`
- [PentestGPT](https://github.com/GreyDGL/PentestGPT) - Pioneering LLM-powered penetration testing assistant designed to guide and automate interactive offensive workflows. `OSS` `AI-Agent` `Self-Hosted`
- [RedAmon](https://github.com/samugit83/redamon) - Self-hosted agentic red team framework that maps your attack surface into a graph and runs autonomous exploitation from a Kali sandbox with human oversight. `OSS` `AI-Agent` `Self-Hosted`
- [Shannon](https://github.com/KeygraphHQ/shannon) - White-box autonomous AI pentester by Keygraph that reads source code, maps attack paths, and runs real exploits against live apps with SARIF/PDF reporting and CI/CD actions. `OSS` `AI-Agent` `CI-Ready`
- [Strix](https://github.com/usestrix/strix) - Open-source multi-agent AI penetration testing platform that dynamically tests web apps, APIs, and codebases, validating findings with reproducible PoCs and fix guidance. `OSS` `AI-Agent` `CI-Ready`
- [Xalgorix](https://github.com/xalgorix/xalgorix) - Open-source AI penetration testing agent that runs structured multi-phase web and API assessments with exploit verification and CVSS-scored PDF reports. `OSS` `AI-Agent` `Self-Hosted`

### Offensive MCP Servers & AI-Tool Bridges

Connect coding assistants and autonomous agents (Claude Code, Cursor, Codex, custom runners) directly to real security tools via the Model Context Protocol.

- [ARTEX-CC](https://github.com/sresarehumantoo/ARTEX-CC) - Exposes ARTEX's penetration testing workflow as MCP tools callable directly from Claude Code. `OSS` `MCP`
- [BloodHound-MCP-AI](https://github.com/mordavid/bloodhound-mcp-ai) - MCP server connecting BloodHound Active Directory attack-path graphs to LLM clients for natural-language graph querying. `OSS` `MCP`
- [Burp MCP Server Scanner](https://github.com/PortSwigger/mcp-server-scanner) - Official PortSwigger Burp Suite extension for discovering and security-testing target MCP servers (tools, resources, prompts, and JSON-RPC 2.0 endpoints). `OSS` `MCP`
- [Burp Suite MCP Server](https://github.com/PortSwigger/mcp-server) - Official PortSwigger extension exposing Burp Suite proxy history, HTTP/1.1 & HTTP/2 request crafting, Repeater, and Intruder directly to AI clients. `OSS` `MCP`
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) - MCP server for Ghidra enabling AI-assisted decompilation, symbol renaming, cross-reference analysis, and reverse engineering. `OSS` `MCP`
- [HexStrike AI](https://github.com/0x4m4/hexstrike-ai) - Comprehensive MCP server exposing 150+ offensive security tools (recon, web, cloud, password, binary, CTF) to AI agents; also packaged in Kali Linux. `OSS` `MCP` `Self-Hosted`
- [Kali MCP (pabpereza/kali-mcp)](https://github.com/pabpereza/kali-mcp) - MCP server connecting AI agents to a Kali Linux environment to orchestrate ethical hacking workflows *(see also Dockerized [zebbern/zebbern-kali-mcp](https://github.com/zebbern/zebbern-kali-mcp))*. `OSS` `MCP`
- [Nuclei MCP](https://github.com/addcontent/nuclei-mcp) - MCP server integrating ProjectDiscovery's Nuclei scanner for targeted template selection and automated execution by AI assistants. `OSS` `MCP`

### Commercial Autonomous Pentesting & BAS Platforms

- [Escape](https://escape.tech/) - Automated API and web application discovery and business-logic security testing platform. `Commercial` `CI-Ready`
- [Ethiack](https://ethiack.com/) - Autonomous hacking platform combining AI agents with vetted human ethical hackers for continuous pentesting. `Commercial`
- [Horizon3.ai NodeZero](https://www.horizon3.ai/) - Autonomous internal and external penetration testing platform verifying exploitable enterprise attack paths. `Commercial`
- [Mindgard](https://mindgard.ai/) - Automated continuous red teaming and runtime defense focused on AI systems and enterprise applications. `Commercial`
- [Pentera](https://pentera.io/) - Automated Security Validation (ASV) and breach-and-attack simulation platform across internal networks, cloud, and external attack surfaces. `Commercial`
- [XBOW](https://xbow.com/) - Autonomous offensive security platform using specialized AI agents for high-speed web vulnerability discovery and exploitation. `Commercial`

### Detecting Autonomous Attack Agents (Purple Team)

- [Agentic Attack Detections](https://github.com/ThreatDefence/agentic-attack-detections) - Community detection rules and telemetry signatures for identifying autonomous offensive agents (including ARTEX, OpenHack, CAI, and similar agentic frameworks) in live environments. `OSS`

---

## Part 2: Awesome Classic Offensive & Red Teaming Tools

The battle-tested, daily-driver tools relied on by pentesters, bug bounty hunters, and red team operators worldwide.

### Web Application & API Testing

- [Arjun](https://github.com/s0md3v/Arjun) - Fast HTTP parameter discovery suite for uncovering hidden query, JSON, and form parameters on web endpoints. `OSS`
- [Burp Suite](https://portswigger.net/burp) - The industry-standard web security testing toolkit featuring intercepting proxy, Repeater, Intruder, Collaborator, Scanner, and a massive BApp ecosystem. `Freemium`
- [Caido](https://caido.io/) - Fast, lightweight, Rust-based web security auditing proxy with a modern client/server architecture and growing plugin ecosystem. `Freemium`
- [CyberChef](https://github.com/gchq/CyberChef) - The "Cyber Swiss Army Knife" web app by GCHQ for encoding, decoding, encryption, compression, and payload analysis. `OSS`
- [Dalfox](https://github.com/hahwul/dalfox) - Fast parameter analyzer and XSS scanning tool built in Go with DOM analysis and BAV checks. `OSS`
- [Feroxbuster](https://github.com/epi052/feroxbuster) - High-speed, recursive content discovery and forced-browsing tool written in Rust. `OSS`
- [ffuf](https://github.com/ffuf/ffuf) - Fast web fuzzer written in Go for directory discovery, parameter brute-forcing, vhost enumeration, and custom fuzzing. `OSS`
- [Gobuster](https://github.com/OJ/gobuster) - Fast directory, file, DNS subdomain, S3 bucket, and virtual host brute-forcing tool written in Go. `OSS`
- [InQL](https://github.com/doyensec/inql) - GraphQL security testing scanner and Burp Suite extension by Doyensec for introspection analysis and query generation. `OSS`
- [Interactsh](https://github.com/projectdiscovery/interactsh) - Open-source out-of-band (OOB) interaction server and client (DNS, HTTP, SMTP, LDAP) for validating blind SSRF, XXE, and RCE. `OSS` `Self-Hosted`
- [JWT_Tool](https://github.com/ticarpi/jwt_tool) - Comprehensive toolkit for validating, forging, scanning, and tampering with JSON Web Tokens (JWTs). `OSS`
- [Kiterunner](https://github.com/assetnote/kiterunner) - Context-aware API endpoint discovery tool designed to find shadow REST/GraphQL routes using Swagger/OpenAPI-derived datasets. `OSS`
- [mitmproxy](https://github.com/mitmproxy/mitmproxy) - Interactive, scriptable TLS-capable intercepting HTTP/HTTPS/WebSocket proxy with Python addon support. `OSS`
- [Nuclei](https://github.com/projectdiscovery/nuclei) - Fast, template-driven vulnerability scanner backed by thousands of community YAML templates for CVEs, misconfigurations, and exposures. `OSS` `CI-Ready`
- [OWASP ZAP](https://github.com/zaproxy/zaproxy) - Free, open-source web application security scanner and intercepting proxy maintained by the OWASP/Checkmarx community. `OSS` `CI-Ready`
- [SQLmap](https://github.com/sqlmapproject/sqlmap) - Automatic SQL injection detection and database takeover tool supporting all major DBMS engines. `OSS`
- [testssl.sh](https://github.com/testssl/testssl.sh) - Fast command-line tool for auditing TLS/SSL protocols, ciphers, certificates, and cryptographic flaws on any port. `OSS`

### Reconnaissance, OSINT & Secret Hunting

- [Amass](https://github.com/owasp-amass/amass) - In-depth attack surface mapping and external asset discovery engine combining passive OSINT and active DNS enumeration. `OSS`
- [Censys](https://search.censys.io/) - Internet-wide host, certificate, and attack-surface search engine favored alongside Shodan for external reconnaissance. `Freemium`
- [dnstwist](https://github.com/elceef/dnstwist) - Domain name permutation engine for discovering lookalike domains, phishing infrastructure, and brand squatting. `OSS`
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Fast secret scanner for detecting hardcoded passwords, API keys, and tokens across git repositories and CI pipelines. `OSS` `CI-Ready`
- [Httpx](https://github.com/projectdiscovery/httpx) - Multi-purpose HTTP toolkit for probing live hosts, fingerprinting tech stacks, and extracting status/title/TLS metadata at scale. `OSS`
- [Katana](https://github.com/projectdiscovery/katana) - Next-generation web crawling and spidering framework with headless browser support for modern JavaScript apps. `OSS`
- [Masscan](https://github.com/robertdavidgraham/masscan) - Asynchronous TCP port scanner capable of scanning huge IP ranges at high packet rates. `OSS`
- [Naabu](https://github.com/projectdiscovery/naabu) - Fast port scanner written in Go focused on reliability and seamless piping into other ProjectDiscovery tools. `OSS`
- [Nmap](https://nmap.org/) - The foundational network discovery, port scanning, OS fingerprinting, and NSE scripting utility. `OSS`
- [RustScan](https://github.com/bee-san/RustScan) - Ultra-fast modern port scanner written in Rust that automatically pipes discovered ports into Nmap. `OSS`
- [Shodan](https://www.shodan.io/) - Internet-wide search engine for exposed services, banners, industrial control systems, and cloud assets. `Freemium`
- [Subfinder](https://github.com/projectdiscovery/subfinder) - High-speed passive subdomain discovery tool aggregating dozens of passive data sources. `OSS`
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Secret discovery engine that finds, classifies, and actively verifies leaked credentials across git repos, S3, Slack, Docker images, and filesystems. `OSS` `CI-Ready`
- [Wireshark](https://www.wireshark.org/) - Industry-standard network protocol analyzer and packet capture utility (paired with the `tshark` CLI) for deep traffic inspection. `OSS`

### Wordlists, Passwords & Credential Attacks

- [Assetnote Wordlists](https://wordlists.assetnote.io/) - Continuously updated, research-grade wordlists for modern web apps, APIs, cloud paths, and technology-specific endpoints. `OSS`
- [CeWL](https://github.com/digininja/CeWL) - Custom wordlist generator that spiders target websites to build domain-specific dictionaries for password auditing. `OSS`
- [Hashcat](https://github.com/hashcat/hashcat) - World's fastest GPU-accelerated password recovery utility supporting hundreds of hash types and rule-based attacks. `OSS`
- [John the Ripper](https://github.com/openwall/john) - Classic, versatile open-source offline password cracker with broad format coverage (community Jumbo edition). `OSS`
- [Kerbrute](https://github.com/ropnop/kerbrute) - Fast Go tool for enumerating valid Active Directory accounts and password-spraying via Kerberos pre-authentication. `OSS`
- [SecLists](https://github.com/danielmiessler/SecLists) - The definitive collection of wordlists for usernames, passwords, URLs, fuzzing payloads, and web shells. `OSS`
- [THC-Hydra](https://github.com/vanhauser-thc/thc-hydra) - Classic parallelized online network login cracker supporting dozens of protocols *(repository archived)*. `OSS`

### Exploitation, C2 & Adversary Emulation

- [AdaptixC2](https://github.com/Adaptix-Framework/AdaptixC2) - Modern, extensible open-source post-exploitation and Command & Control framework with teamserver, multi-listener architecture, and BOF/extension support. `OSS`
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) - Library of simple, focused, MITRE ATT&CK-mapped tests for validating security controls and detections. `OSS`
- [Brute Ratel C4](https://bruteratel.com/) - Commercial adversary simulation and red team C2 platform focused on OPSEC and modern EDR evasion research. `Commercial`
- [Cobalt Strike](https://www.cobaltstrike.com/) - Commercial threat emulation and red team operations platform with Beacon, Malleable C2 profiles, and BOF extensibility. `Commercial`
- [Havoc](https://github.com/HavocFramework/Havoc) - Modern, malleable open-source C2 framework featuring sleep obfuscation, indirect syscalls, and a sleek Qt operator UI *(repository archived)*. `OSS`
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework) - World's most widely used exploitation framework with thousands of exploit modules, payloads, auxiliary scanners, and Meterpreter. `OSS`
- [MITRE Caldera](https://github.com/mitre/caldera) - Automated adversary emulation platform built on MITRE ATT&CK for continuous purple-team validation and autonomous red-team exercises. `OSS` `Self-Hosted`
- [Mythic](https://github.com/its-a-feature/Mythic) - Cross-platform, collaborative C2 framework using Dockerized polyglot agents (Apollo, Medusa, Poseidon, etc.) and a web UI. `OSS` `Self-Hosted`
- [RedELK](https://github.com/outflanknl/RedELK) - Red team SIEM and C2 redirector monitoring stack by Outflank for tracking operator actions and spotting blue-team sandboxes. `OSS` `Self-Hosted`
- [Sliver](https://github.com/BishopFox/sliver) - Cross-platform, open-source adversary emulation and C2 framework by Bishop Fox supporting mTLS, WireGuard, HTTP(S), and DNS implants. `OSS` `Self-Hosted`
- [VECTR](https://github.com/SecurityRiskAdvisors/VECTR) - Open-source purple team tracking platform mapping red team adversary emulation campaigns directly against blue team detections and MITRE ATT&CK coverage. `OSS` `Self-Hosted`

### BOFs, Payloads & Defense Evasion

- [BofAllTheThings](https://github.com/N7WEra/BofAllTheThings) - Curated index of community Beacon Object Files (BOFs) spanning reconnaissance, lateral movement, evasion, and credential access. `OSS`
- [COFFLoader](https://github.com/trustedsec/COFFLoader) - Standalone Common Object File Format (COFF) loader by TrustedSec for executing BOFs across custom and open-source C2 frameworks. `OSS`
- [CS-Remote-OPs-BOF](https://github.com/trustedsec/CS-Remote-OPs-BOF) - TrustedSec BOF suite for stealthy remote Windows operations (services, registry, scheduled tasks, and process management). `OSS`
- [CS-Situational-Awareness-BOF](https://github.com/trustedsec/CS-Situational-Awareness-BOF) - Essential TrustedSec BOF collection replacing noisy OS commands (`whoami`, `ipconfig`, `ldapsearch`, etc.) with in-process execution. `OSS`
- [Donut](https://github.com/TheWover/donut) - Generates position-independent shellcode from VBScript, JScript, EXE, DLL, and .NET assemblies for in-memory execution. `OSS`
- [ScareCrow](https://github.com/optiv/ScareCrow) - Payload creation framework designed to study EDR hooking, DLL unhooking, and signed-binary sideloading *(repository archived)*. `OSS`
- [Seatbelt](https://github.com/GhostPack/Seatbelt) - C# project from GhostPack performing deep Windows host situational awareness and defensive-control checks. `OSS`

### Active Directory & Internal Network

- [BloodHound CE](https://github.com/SpecterOps/BloodHound) - Graph-based attack path discovery platform for Active Directory and Azure/Entra ID environments by SpecterOps. `OSS` `Self-Hosted`
- [BloodyAD](https://github.com/CravateRouge/bloodyAD) - Modern Active Directory privilege escalation framework for ACL abuse, RBCD, Shadow Credentials, and LDAP object manipulation. `OSS`
- [Certipy](https://github.com/ly4k/Certipy) - Essential offensive tool for enumerating and abusing Active Directory Certificate Services (AD CS) misconfigurations (ESC1–ESC15+). `OSS`
- [Coercer](https://github.com/p0dalirius/Coercer) - Automatically coerces Windows servers to authenticate to arbitrary machines across 15+ RPC methods for NTLM/Kerberos relay testing. `OSS`
- [DonPAPI](https://github.com/login-securite/DonPAPI) - Remote DPAPI secret extraction tool for auditing stored Windows credentials, browser data, and certificates across domain machines. `OSS`
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) - Purpose-built Windows Remote Management (WinRM) shell for red team post-exploitation with PowerShell/in-memory loading helpers. `OSS`
- [Impacket](https://github.com/fortra/impacket) - Foundational collection of Python classes and offensive scripts (`secretsdump`, `psexec`, `ntlmrelayx`, `GetUserSPNs`, etc.) for working with network protocols. `OSS`
- [krbrelayx](https://github.com/dirkjanm/krbrelayx) - Toolkit for Kerberos relaying, unconstrained delegation abuse, and DNS record manipulation in Active Directory. `OSS`
- [lsassy](https://github.com/login-securite/lsassy) - Python tool for remotely extracting credentials from LSASS across multiple stealthy dumping methods without dropping Mimikatz on disk. `OSS`
- [Mimikatz](https://github.com/gentilkiwi/mimikatz) - Classic Windows security research tool for credential extraction, Kerberos ticket manipulation (Golden/Silver Tickets), and DCSync. `OSS`
- [mitm6](https://github.com/dirkjanm/mitm6) - IPv6 DNS takeover tool paired with `ntlmrelayx` to capture and relay authentication on dual-stack enterprise networks. `OSS`
- [NanoDump](https://github.com/fortra/nanodump) - Flexible, OPSEC-conscious LSASS minidump tool and BOF supporting indirect syscalls and signature-evading dump formats. `OSS`
- [NetExec (nxc)](https://github.com/Pennyw0rth/NetExec) - Actively maintained community successor to CrackMapExec for large-scale Active Directory, SMB, WinRM, LDAP, MSSQL, and SSH assessment. `OSS`
- [Responder](https://github.com/lgandx/Responder) - LLMNR, NBT-NS, and mDNS poisoner with built-in rogue authentication servers for internal network credential capture. `OSS`
- [Rubeus](https://github.com/GhostPack/Rubeus) - C# toolset for raw Kerberos interaction, roasting, delegation abuse, and ticket manipulation. `OSS`
- [SCCMHunter](https://github.com/garrettfoster13/sccmhunter) - Dedicated post-exploitation tool for identifying, profiling, and abusing Microsoft SCCM/MECM infrastructure in enterprise Active Directory networks. `OSS`
- [Snaffler](https://github.com/SnaffCon/Snaffler) - Hunts accessible Windows SMB shares for hardcoded credentials, configuration files, keys, and sensitive operational data. `OSS`

### Pivoting, Tunneling & Post-Exploitation

- [Chisel](https://github.com/jpillora/chisel) - Fast, single-binary TCP/UDP tunnel transported over HTTP and secured via SSH. `OSS`
- [Ligolo-ng](https://github.com/nicocha30/ligolo-ng) - Advanced, lightweight tunneling tool using TUN interfaces to pivot through internal subnets without proxychains friction. `OSS`
- [PEASS-ng](https://github.com/peass-ng/PEASS-ng) - Privilege Escalation Awesome Scripts Suite (`LinPEAS`, `WinPEAS`) for rapid local privilege escalation auditing on Linux, macOS, and Windows. `OSS`
- [sshuttle](https://github.com/sshuttle/sshuttle) - Transparent proxy server that acts like a poor-man's VPN over SSH without requiring admin privileges on the remote host. `OSS`

### Cloud, Identity & Kubernetes Red Teaming

- [AADInternals](https://github.com/Gerenios/AADInternals) - Comprehensive PowerShell toolkit for administering and assessing Microsoft Entra ID (Azure AD) and Microsoft 365 tenants. `OSS`
- [CDK](https://github.com/cdk-team/CDK) - Zero-dependency container and Kubernetes penetration testing toolkit for container escape, metadata abuse, and cluster pivoting. `OSS`
- [CloudFox](https://github.com/BishopFox/cloudfox) - Situational awareness tool by Bishop Fox that identifies exploitable attack paths in AWS, Azure, and GCP environments. `OSS`
- [GraphRunner](https://github.com/dafthack/GraphRunner) - Post-exploitation PowerShell toolkit for interacting with Microsoft Graph (SharePoint, Teams, OneDrive, email, and app consent auditing). `OSS`
- [kube-hunter](https://github.com/aquasecurity/kube-hunter) - Penetration testing utility that hunts for security weaknesses across Kubernetes clusters from external or in-cluster vantage points. `OSS`
- [MAAD-AF](https://github.com/vectra-ai-research/MAAD-AF) - Interactive open-source attack emulation framework by Vectra AI for testing Microsoft 365 and Entra ID detections and controls. `OSS`
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - Modular open-source AWS exploitation framework by Rhino Security Labs for cloud enumeration, privilege escalation, and persistence testing. `OSS`
- [Peirates](https://github.com/inguardians/peirates) - Kubernetes penetration testing tool for escalating privileges, pivoting across namespaces, and harvesting service account tokens. `OSS`
- [PMapper](https://github.com/nccgroup/PMapper) - AWS IAM graph analysis tool by NCC Group for discovering hidden IAM privilege-escalation paths. `OSS`
- [Prowler](https://github.com/prowler-cloud/prowler) - Open-source multi-cloud security assessment and posture auditing tool across AWS, Azure, GCP, Kubernetes, and M365. `OSS` `CI-Ready`
- [ROADtools](https://github.com/dirkjanm/ROADtools) - Framework for interacting with and auditing Microsoft Entra ID (Azure AD) via Graph APIs, token analysis, and offline exploration. `OSS`
- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) - Multi-cloud security auditing tool by NCC Group that maps cloud configuration posture into an interactive HTML report. `OSS`
- [Stratus Red Team](https://github.com/DataDog/stratus-red-team) - "Atomic Red Team for the cloud" by Datadog — detonate realistic, MITRE ATT&CK-mapped cloud attack techniques across AWS, Azure, GCP, Entra ID, and Kubernetes. `OSS`
- [TokenTactics](https://github.com/rvrsh3ll/TokenTactics) - Azure and Microsoft 365 token manipulation toolkit for testing device-code phishing and token refresh attack paths. `OSS`

### CI/CD & Code Auditing

- [Gato-X](https://github.com/AdnaneKhan/gato-x) - GitHub Actions attack and enumeration toolkit for identifying self-hosted runner takeovers, `pull_request_target` injection, and CI/CD privilege escalation. `OSS`
- [Semgrep](https://github.com/semgrep/semgrep) - Fast, multi-language static analysis engine favored by whitebox pentesters for writing custom source-to-sink vulnerability hunting rules in minutes. `OSS` `CI-Ready`
- [Trivy](https://github.com/aquasecurity/trivy) - Comprehensive vulnerability, misconfiguration, SBOM, and secret scanner for container images, IaC, git repos, and Kubernetes clusters. `OSS` `CI-Ready`
- [Zizmor](https://github.com/zizmorcore/zizmor) - Fast static analysis tool dedicated to uncovering security vulnerabilities and template injections in GitHub Actions workflows. `OSS` `CI-Ready`

### Social Engineering & Phishing Simulation

- [Evilginx](https://github.com/kgretzky/evilginx2) - Adversary-in-the-middle (AiTM) phishing framework for testing resilience against session cookie theft and MFA bypasses during authorized engagements. `OSS`
- [GoPhish](https://github.com/gophish/gophish) - Open-source phishing campaign framework with clean web UI, landing page cloning, tracking, and REST API. `OSS` `Self-Hosted`

### Mobile, Binary & Reverse Engineering

- [Apktool](https://github.com/iBotPeaches/Apktool) - Essential Android reverse engineering tool for decoding APK resources, disassembling smali bytecode, and rebuilding patched apps. `OSS`
- [Binary Ninja](https://binary.ninja/) - Modern, extensible reverse engineering platform with multiple intermediate languages (LLIL/MLIL/HLIL) and Python/C++ APIs. `Freemium`
- [Frida](https://github.com/frida/frida) - Dynamic instrumentation toolkit for injecting JavaScript/native hooks into Android, iOS, Windows, macOS, and Linux apps at runtime. `OSS`
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Open-source software reverse engineering (SRE) suite developed by the NSA featuring a powerful multi-architecture decompiler. `OSS`
- [IDA Pro / IDA Free](https://hex-rays.com/ida-pro/) - Industry-benchmark interactive disassembler and Hex-Rays decompiler for binary vulnerability research and malware analysis. `Freemium`
- [JADX](https://github.com/skylot/jadx) - Fast DEX-to-Java decompiler with GUI and CLI, widely regarded as the primary tool for inspecting Android application source code. `OSS`
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - Automated all-in-one mobile application (Android/iOS/Windows) static and dynamic security analysis framework. `OSS` `Self-Hosted`
- [Objection](https://github.com/sensepost/objection) - Runtime mobile exploration toolkit powered by Frida for SSL pinning bypass, filesystem inspection, and memory dumping without jailbreaking/rooting. `OSS`
- [pwntools](https://github.com/Gallopsled/pwntools) - Standard Python CTF and exploit development library simplifying shellcraft, ROP chains, ELF/GDB interaction, and remote exploitation. `OSS`
- [Rizin](https://github.com/rizinorg/rizin) - Free, open-source, modular reverse engineering framework and binary analysis CLI (with the [Cutter](https://github.com/rizinorg/cutter) GUI). `OSS`
- [x64dbg](https://github.com/x64dbg/x64dbg) - Open-source x64/x32 Windows debugger with rich scripting, plugin support, and memory/breakpoint inspection for exploit development. `OSS`

### Wireless, Hardware & Physical Red Teaming

- [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) - Complete suite of tools for auditing Wi-Fi network security (monitoring, packet capture, WPA/WPA2 cracking, and replay attacks). `OSS`
- [Bettercap](https://github.com/bettercap/bettercap) - Swiss-army knife for Wi-Fi, Bluetooth Low Energy (BLE), wireless HID, and IPv4/IPv6 network reconnaissance and MITM testing. `OSS`
- [Flipper Zero](https://flipperzero.one/) - Portable multi-tool for authorized hardware, sub-GHz, RFID/NFC, infrared, and BadUSB physical security assessments. `Commercial`
- [hcxdumptool](https://github.com/ZerBea/hcxdumptool) - Lightweight tool for capturing PMKIDs and handshakes from wireless devices for Hashcat WPA/WPA2/WPA3 auditing. `OSS`
- [Proxmark3 (Iceman)](https://github.com/RfidResearchGroup/proxmark3) - Industry-standard open-source firmware and hardware platform for RFID and NFC physical access-control research. `OSS`

### Attack Environments & Distributions

- [BlackArch Linux](https://blackarch.org/) - Arch Linux-based penetration testing distribution and repository housing thousands of offensive security packages. `OSS`
- [Commando VM](https://github.com/mandiant/commando-vm) - Automated Windows-based offensive security distribution by Mandiant preloaded with Active Directory, .NET, and C2 operator tooling. `OSS`
- [Exegol](https://github.com/ThePorgs/Exegol) - Modern, Docker-based red team and pentesting environment featuring clean per-engagement containers, tmux/zsh ergonomics, and curated AD/web/cloud toolsets. `Freemium` `Self-Hosted`
- [Kali Linux](https://www.kali.org/) - The standard Debian-based penetration testing and red teaming distribution maintained by OffSec. `OSS`
- [Parrot OS](https://www.parrotsec.org/) - Lightweight, security-focused Linux distribution tailored for pentesting, red teaming, and privacy-conscious operators. `OSS`

### Reporting & Engagement Management

- [Dradis CE](https://github.com/dradis/dradis-ce) - Open-source collaboration and reporting framework that consolidates outputs from Nmap, Burp, Nuclei, and manual notes. `OSS` `Self-Hosted`
- [Ghostwriter](https://github.com/GhostManager/Ghostwriter) - SpecterOps' open-source red team project management, infrastructure tracking, C2 activity logging, and customizable report engine. `OSS` `Self-Hosted`
- [Obsidian](https://obsidian.md/) - Local-first Markdown knowledge base widely adopted by operators for engagement notes, attack graphs, and exam documentation. `Freemium`
- [PlexTrac](https://plextrac.com/) - Commercial pentest reporting, purple-team collaboration, and remediation tracking platform. `Commercial`
- [PwnDoc](https://github.com/pwndoc/pwndoc) - Lightweight, self-hosted penetration test reporting application with reusable vulnerability libraries and DOCX export. `OSS` `Self-Hosted`
- [SysReptor](https://github.com/Syslifters/sysreptor) - Customizable Markdown-to-PDF pentest reporting platform with built-in templates for OffSec OSCP+/OSEP and Hack The Box CPTS/CAPE exams. `Freemium` `Self-Hosted`

---

## Part 3: Red Teaming AI, LLMs & Agentic Systems

Tools specifically built to attack and evaluate **AI models, RAG pipelines, MCP servers, and autonomous agents** (prompt injection, jailbreaking, tool poisoning, data leakage, and excessive agency).

- [Augustus](https://github.com/praetorian-inc/augustus) - Fast, single-binary Go LLM vulnerability scanner by Praetorian with 200+ adversarial probes across 28 model providers, built for concurrent production security testing. `OSS` `CI-Ready`
- [DeepTeam](https://github.com/confident-ai/deepteam) - Open-source LLM and AI agent red teaming framework (Apache-2.0) with 50+ vulnerability checks and multi-turn attacks mapped to OWASP LLM/Agentic Top 10, NIST AI RMF, and MITRE ATLAS. `OSS` `CI-Ready`
- [Garak](https://github.com/NVIDIA/garak) - NVIDIA's open-source LLM vulnerability scanner probing for prompt injection, jailbreaks, hallucination, data leakage, and encoding attacks. `OSS` `CI-Ready`
- [Giskard](https://github.com/Giskard-AI/giskard) - Open-source testing and automated red teaming framework for ML models, RAG applications, and Python AI agents. `OSS` `CI-Ready`
- [HiddenLayer](https://hiddenlayer.com/) - Commercial AI security platform offering automated adversarial model red teaming, model scanning, and runtime protection. `Commercial`
- [Lakera Red](https://www.lakera.ai/) - Commercial automated GenAI red teaming and runtime guardrail platform for enterprise LLM deployments. `Commercial`
- [Promptfoo](https://github.com/promptfoo/promptfoo) - Popular CLI and CI/CD red teaming & evaluation suite for LLMs, RAG apps, and AI agents with OWASP-aligned plugins and rich visual reports. `OSS` `CI-Ready`
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft's open-source Python Risk Identification Tool for automated scans, adaptive multi-turn adversarial campaigns, and scoring against generative AI systems *(canonical repo under `microsoft/PyRIT`)*. `OSS` `Self-Hosted`
- [Snyk Agent Scan (mcp-scan)](https://github.com/snyk/agent-scan) - Security scanner auditing MCP servers, tool descriptions, and agent skills for tool poisoning, rug pulls, cross-origin escalations, and indirect prompt injection. `OSS` `MCP` `CI-Ready`

---

## Part 4: Certifications & Training

Practical, respected hands-on certifications and specialized operator training paths across penetration testing, red teaming, cloud, and AI security.

### Certification Progression Roadmap

```mermaid
flowchart LR
    F["Foundations: eJPT / PNPT"] --> P["Core Pentesting: HTB CPTS / OSCP+"]
    P --> AD["Active Directory & Red Team Ops: CRTP -> CRTO / CRTO II -> OSEP / HTB CAPE"]
    P --> WEB["Web & Exploit Dev: BSCP / HTB CWES -> OSWE / OSED"]
    P --> CLD["Cloud Red Teaming: CARTP -> CARTE"]
    P --> AI["AI Red Teaming: CAISP / HTB Offensive AI -> OSAI / OSAI+"]
```

### Certification Matrix at a Glance

| Certification | Provider | Focus Area | Level | Exam Format |
| :--- | :--- | :--- | :--- | :--- |
| **PNPT** | TCM Security | Practical external/internal pentest & debrief | Foundational–Int. | 5-day practical + report & live debrief |
| **HTB CPTS** | Hack The Box | Full-scope web, network & AD pentesting | Intermediate | 10-day hands-on lab + commercial report |
| **OSCP / OSCP+** | OffSec | Industry-benchmark network & AD pentesting | Intermediate | 24-hour proctored practical + report |
| **BSCP** | PortSwigger | Advanced web exploitation using Burp Suite | Intermediate | 4-hour hands-on practical |
| **CRTP** | Altered Security | Attacking & defending Active Directory | Intermediate | 24-hour hands-on AD lab + report |
| **CRTO** | Zero-Point Security | Red team C2 tradecraft & OPSEC (Cobalt Strike) | Intermediate–Adv. | 48-hour hands-on adversary simulation |
| **OSEP** | OffSec | AV/EDR evasion & hardened AD exploitation | Advanced | 48-hour proctored practical + report |
| **HTB CAPE** | Hack The Box | Advanced Active Directory & AD CS red teaming | Advanced | 10-day hands-on AD enterprise lab |
| **CARTP / CARTE** | Altered Security | Azure & Microsoft Entra ID red teaming | Int.–Advanced | 24-hour hands-on Azure lab + report |
| **OSAI / OSAI+** | OffSec | End-to-end AI, RAG & multi-agent red teaming | Advanced | 24-hour proctored practical + report |

### Pentesting & Foundations

- [eJPT (INE Security)](https://ine.com/security/certifications/ejpt-certification) - Accessible, 100% hands-on entry-level penetration testing certification covering host/network auditing and web basics.
- [HTB CPTS (Certified Penetration Testing Specialist)](https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist) - Rigorous 10-day practical exam testing real-world vulnerability chaining, Active Directory, and commercial-grade reporting.
- [OSCP / OSCP+ (OffSec PEN-200)](https://www.offsec.com/courses/pen-200/) - Widely recognized benchmark hands-on penetration testing certification covering enumeration, exploitation, pivoting, and AD fundamentals.
- [PNPT (Practical Network Penetration Tester)](https://certifications.tcm-sec.com/pnpt/) - Realistic engagement-style exam by TCM Security requiring OSINT, external/internal compromise, Active Directory takeover, a written report, and a live executive debrief.

### Red Team Operations, Active Directory & Evasion

- [CRTO (Red Team Ops — Zero-Point Security)](https://www.zeropointsecurity.co.uk/course/red-team-ops) - The go-to first red team operator certification focused on C2 workflows, OPSEC, Kerberos, delegation, and operating under realistic defenses.
- [CRTO II (Red Team Ops II — Zero-Point Security)](https://www.zeropointsecurity.co.uk/course/red-team-ops-ii) - Follow-up adversary simulation certification targeting hardened enterprise defenses, EDR telemetry, WDAC, and custom tradecraft.
- [CRTP & CRTE (Altered Security)](https://www.alteredsecurity.com/certifications) - Hands-on Active Directory red teaming ladder focused on living-off-the-land feature abuse across patched multi-domain forests with Defender/MDE/MDI.
- [GIAC GRTP / GPEN / GXPN](https://www.giac.org/focus-areas/offensive-operations) - SANS/GIAC offensive operations certifications covering enterprise red team ops (SEC565), penetration testing (SEC560), and advanced exploit research (SEC660).
- [HTB CAPE (Certified Active Directory Pentesting Expert)](https://academy.hackthebox.com/preview/certifications/htb-certified-active-directory-pentesting-expert) - Deep enterprise Active Directory certification covering AD CS, WSUS, Exchange, domain trusts, and C2-driven internal operations.
- [OSEP (OffSec PEN-300)](https://www.offsec.com/courses/pen-300/) - Advanced evasion and breaching-defenses certification covering custom payloads, AV/EDR bypass, AppLocker/CLM bypass, and hardened AD environments.

### Web, Exploit Development & Cloud Red Teaming

- [BSCP (Burp Suite Certified Practitioner)](https://portswigger.net/web-security/certification) - Highly respected, pure hands-on web application exploitation exam paired with PortSwigger's free Web Security Academy.
- [CARTP & CARTE (Altered Security)](https://www.alteredsecurity.com/cartp) - Practical Azure and Entra ID red teaming certifications covering cloud identity abuse, hybrid setups, and OPSEC-focused cloud operations.
- [HTB CWES (Certified Web Exploitation Specialist)](https://academy.hackthebox.com/preview/certifications/htb-certified-web-exploitation-specialist) - Practical web application and bug-bounty-oriented exploitation certification from Hack The Box Academy.
- [OSED (OffSec EXP-301)](https://www.offsec.com/courses/exp-301/) - Windows user-mode exploit development certification covering reverse engineering, custom shellcode, ROP chains, and ASLR/DEP bypasses.
- [OSWE (OffSec WEB-300)](https://www.offsec.com/courses/web-300/) - White-box web application security certification focused on source code review and chaining complex vulnerabilities into RCE.

### AI & LLM Red Teaming Certifications

- [CAISP (Certified AI Security Professional)](https://www.practical-devsecops.com/certified-ai-security-professional/) - Hands-on AI/LLM security certification by Practical DevSecOps covering adversarial testing, guardrails, and AI SecOps.
- [HTB Certified Offensive AI Expert](https://academy.hackthebox.com/preview/certifications/htb-certified-offensive-ai-expert) - Practical offensive AI security certification aligned with the HTB Academy [AI Red Teamer path](https://academy.hackthebox.com/path/preview/ai-red-teamer).
- [OSAI / OSAI+ (OffSec AI-300)](https://www.offsec.com/courses/ai-300/) - Advanced 24-hour hands-on AI red teaming certification covering RAG pipelines, vector databases, multi-agent abuse, and AI supply-chain exploitation.

### Specialized Courses & Academies

- [Antisyphon Training](https://www.antisyphontraining.com/) - Practitioner-taught offensive, Active Directory, and defensive courses including Pay-What-You-Can tracks.
- [Maldev Academy](https://maldevacademy.com/) - Deep technical training on malware development, loaders, syscalls, and EDR evasion from first principles.
- [Sektor7 Institute](https://institute.sektor7.net/) - Focused, self-paced courses on malware development, evasion, and Windows internals for red team operators.
- [SpecterOps Training](https://specterops.io/training/) - Adversary Tactics courses taught by the creators of BloodHound (Red Team Operations, Active Directory, Azure, and Detection Engineering).

---

## Part 5: Community Resources, Labs & Frameworks

### Methodologies & Taxonomies

- [MITRE ATLAS](https://atlas.mitre.org/) - Adversarial Threat Landscape for Artificial-Intelligence Systems — ATT&CK-style matrix for AI/ML and agentic threats.
- [MITRE ATT&CK](https://attack.mitre.org/) - Globally accessible knowledge base of adversary tactics, techniques, and procedures (TTPs) based on real-world observations.
- [OWASP GenAI Security Project](https://genai.owasp.org/) - Home of the OWASP Top 10 for LLM Applications and the OWASP Top 10 for Agentic Applications.
- [OWASP Web Security Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/) - Comprehensive open-source web application and API security testing reference.
- [PTES (Penetration Testing Execution Standard)](http://www.pentest-standard.org/) - Foundational technical guidelines covering pre-engagement through post-exploitation and reporting.

### Exploit Databases & Vulnerability Feeds

- [CISA KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Authoritative catalog of vulnerabilities confirmed to be actively exploited in the wild for realistic prioritization.
- [Exploit-DB / SearchSploit](https://www.exploit-db.com/) - Long-running public archive of proof-of-concept exploits and vulnerable software maintained by OffSec (queryable offline via `searchsploit`).
- [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates) - Massive community-curated YAML library of vulnerability checks, CVEs, exposed panels, and misconfigurations for Nuclei. `OSS`

### Knowledge Bases & Cheat Sheets

- [GTFOBins](https://gtfobins.github.io/) - Curated list of Unix binaries that can be abused to bypass local security restrictions.
- [HackTricks](https://book.hacktricks.wiki/) - Extensive community encyclopedia of penetration testing, cloud, Active Directory, and red teaming techniques.
- [LOLBAS](https://lolbas-project.github.io/) - Living Off The Land Binaries, Scripts, and Libraries for Windows post-exploitation and detection engineering.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Essential collection of useful payloads, bypasses, and methodology cheat sheets for web and infrastructure testing.
- [WADComs](https://wadcoms.github.io/) - Interactive cheat sheet of offensive security commands for Windows and Active Directory environments.

### Labs, Practice Ranges & Benchmarks

- [AgentDojo](https://github.com/ethz-spylab/agentdojo) - Dynamic benchmark environment by ETH Zurich SPYLab for evaluating prompt injection attacks and defenses against tool-using LLM agents. `OSS`
- [CICD-Goat](https://github.com/cider-security-research/cicd-goat) - Deliberately vulnerable CI/CD environment for learning and practicing software supply-chain and pipeline attacks. `OSS` `Self-Hosted`
- [CyberSecEval (Purple Llama)](https://github.com/meta-llama/PurpleLlama) - Meta's open benchmark suite evaluating cybersecurity capabilities and risks of LLMs. `OSS`
- [Gandalf by Lakera](https://gandalf.lakera.ai/) - Free, browser-based prompt injection challenge for building hands-on intuition against progressively hardened LLMs.
- [GOAD (Game of Active Directory)](https://github.com/Orange-Cyberdefense/GOAD) - Automated, self-hostable vulnerable Active Directory lab environment for practicing AD attacks and defense. `OSS` `Self-Hosted`
- [Hack The Box](https://www.hackthebox.com/) - Gamified penetration testing and red team training platform featuring machines, Pro Labs, and Academy modules. `Freemium`
- [Ludus](https://ludus.cloud/) - Self-hosted Proxmox cyber-range automation platform by Bad Sector Labs for deploying realistic AD, EDR, and GOAD red team labs from a single YAML config *(source on [GitLab](https://gitlab.com/badsectorlabs/ludus))*. `OSS` `Self-Hosted`
- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) - Intentionally vulnerable modern web app ideal for testing both manual workflows and AI pentesting agents. `OSS` `Self-Hosted`
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - Free, world-class interactive web security training and labs created by the makers of Burp Suite.
- [TryHackMe](https://tryhackme.com/) - Guided, browser-accessible cybersecurity training paths covering pentesting, red teaming, and SOC defense. `Freemium`

### Bug Bounty Platforms

Authorized crowdsourced security programs where researchers can legally apply web, API, cloud, and AI red teaming skills:

- [Bugcrowd](https://www.bugcrowd.com/) - Crowdsourced bug bounty, vulnerability disclosure (VDP), and penetration-testing-as-a-service platform.
- [HackerOne](https://www.hackerone.com/) - Major global bug bounty and ethical hacking marketplace featuring public and private programs across enterprise and AI targets.
- [Immunefi](https://immunefi.com/) - Leading bug bounty platform for Web3, smart contracts, and decentralized infrastructure.
- [Intigriti](https://www.intigriti.com/) - European bug bounty and agile pentesting platform known for responsive triage and community challenges.
- [YesWeHack](https://www.yeswehack.com/) - Global bug bounty and VDP platform with Dojo training challenges and diverse enterprise scopes.

### Books, Blogs, Podcasts & Communities

- [0xdf Hacks Stuff](https://0xdf.gitlab.io/) - Deep technical write-ups covering Hack The Box machines, Active Directory, and offensive tradecraft.
- [BloodHound Slack](https://bloodhoundhq.slack.com/) - Active community for Active Directory, Azure, and attack-path management practitioners.
- [Critical Thinking – A Bug Bounty Podcast](https://www.criticalthinkingpodcast.io/) - Technical podcast by top bug bounty hunters covering modern web exploitation, tooling, and AI-assisted research.
- [Darknet Diaries](https://darknetdiaries.com/) - Storytelling podcast featuring true stories of red team operations, social engineering, and cyber intrusions.
- [DEF CON AI Village](https://aivillage.org/) - Community of researchers and hackers exploring the security and safety of AI and ML systems.
- [Red Team Field Manual (RTFM) v2](https://www.amazon.com/RTFM-Red-Team-Field-Manual/dp/1098120469) - Compact operator desk reference of essential Linux, Windows, networking, and exploitation commands.
- [Risky Business](https://risky.biz/) - Long-running weekly information security news and commentary podcast respected across offensive and defensive teams.
- [SpecterOps Blog](https://specterops.io/blog/) - High-signal offensive security, Active Directory, cloud identity, and tradecraft research.
- [The Web Application Hacker's Handbook](https://portswigger.net/web-security/web-application-hackers-handbook) - Foundational reference on web application security methodology *(paired with the continually updated Web Security Academy)*.
- [tl;dr sec](https://tldrsec.com/) - Weekly curated newsletter by Clint Gibler covering AppSec, cloud security, AI security, and offensive tooling releases.

### Conferences

- [Black Hat](https://www.blackhat.com/) - Premier technical information security conferences (USA, Europe, Asia, MEA) featuring offensive research briefings and tool Arsenal demos.
- [BSides](https://bsides.org/) - Global network of community-driven, accessible local security conferences run by practitioners for practitioners.
- [DEF CON](https://defcon.org/) - The world's largest hacker convention featuring Villages (Red Team, AI, Cloud, AppSec, Car Hacking, Hardware) and flagship CTFs.
- [Wild West Hackin' Fest](https://www.wildwesthackinfest.com/) - Practitioner-focused offensive and defensive security conference packed with hands-on labs and workshops.

### Related Awesome Lists

- [awesome-ai-pentesting](https://github.com/skyvanguard/awesome-ai-pentesting) - Curated list focused specifically on AI-powered pentesting tools and agents.
- [awesome-pentest](https://github.com/enaqx/awesome-pentest) - Classic curated list of penetration testing resources and tools.
- [Awesome-Red-Team-Operations](https://github.com/JoasASantos/Awesome-Red-Team-Operations) - Deep catalog of red team operations tradecraft, evasion, C2, and BOFs.
- [Red-Teaming-Toolkit](https://github.com/infosecn1nja/Red-Teaming-Toolkit) - Long-running collection of open-source and commercial red teaming tools.

---

## Contributing

Contributions from the security community are warmly welcomed! To keep this list high-signal and easy to browse, please follow these guidelines when opening an issue or Pull Request:

- **Quality & Activity:** Submitted tools must be actively maintained (or widely recognized classics), have clear documentation, and link to the canonical repository or official homepage.
- **Formatting:** Use `- [Name](url) - Concise one-line description ending with a period.` followed by applicable [Legend](#legend) tags.
- **Ordering:** Keep entries **alphabetical** within each subsection.
- **One Tool per PR:** Submit individual PRs for unrelated tools so reviewers can verify links and descriptions quickly.
- **Ethics & Safety:** Do not submit unverified compiled binaries, active malware droppers, or tools built solely for unauthorized abuse. To report a compromised, malicious, or dead link, open an issue immediately.

---

## License

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.
