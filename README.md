# Trevor Malone

### Network Engineering | Cybersecurity | Defensive AI

I'm a technology professional with a background in corporate security, full-stack software development and AI systems engineering, currently transitioning into network operations and cybersecurity.

My focus is on building practical expertise in network infrastructure, security architecture, troubleshooting and AI-assisted network defense.

[Portfolio](https://trevormalone.dev) | [LinkedIn](https://www.linkedin.com/in/trevor-malone-dev)

---

## The Mission

The Mission is my ongoing professional development initiative focused on:

- Network engineering and infrastructure.
- Network security and defensive cybersecurity.
- Artificial intelligence for network defense.
- Evidence-driven research and engineering.
- Continuous technical education and professional certifications.

I document my progress through practical engineering labs, technical audits, research initiatives and reproducible project documentation.

## Network Engineering & Security Labs

Hands-on Cisco Packet Tracer projects developed while preparing for the CompTIA Network+ N10-009 certification.

| Lab | Technical Focus | Status |
| --- | --- | --- |
| [LAB-001 — Alchemy Guild Corporate Campus Network](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-001-Alchemy-Guild-Campus) | Enterprise campus architecture, VLANs, OSPF, DNS | In Development |
| [LAB-002 — VLAN Segmentation & Inter-VLAN Routing](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-002-VLAN-Segmentation) | 802.1Q trunking, VLAN segmentation, SVIs | Completed |
| [LAB-003 — OSPF Fundamentals & Dynamic Routing](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-003-OSPF-Fundamentals) | Dynamic routing, neighbor adjacency, passive interfaces | Completed |
| [LAB-004 — Extended ACLs & Network Access Control](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-004-Extended-ACLs) | Extended ACLs, protocol filtering, security validation | Completed |
| [LAB-005 — Wireless Networking & Security](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-005-Wireless-Networking) | WPA2/AES, DHCP, wireless segmentation, extended ACLs | Completed; limitations documented |
| [LAB-006 — DHCP Relay & Centralized Network Services](https://github.com/Tmalone1250/network_plus/tree/main/labs/LAB-006_DHCP_Relay_and_Centralized_Network_Services) | Centralized DHCP/DNS, relay, independent IOS troubleshooting | Completed; limitations documented |

Each lab emphasizes network architecture, implementation, verification, troubleshooting and documented technical limitations.

[Explore the Network Engineering Repository](https://github.com/Tmalone1250/network_plus)

## Defensive AI Research

Independent research into resource-efficient, evidence-grounded and policy-bounded AI agents for network operations and defensive cybersecurity. My work combines network engineering, Linux, containerized infrastructure and human-supervised AI orchestration.

[Research Repository — ai-defense-research](https://github.com/Tmalone1250/ai-defense-research) | [Portfolio Research](https://trevormalone.dev/research)

### Alchemy Guild Campus — GNS3 Research Testbed

A fictional enterprise campus migrated from Cisco Packet Tracer to GNS3 for reproducible networking and defensive AI experiments. The original Packet Tracer certification labs remain in the separate [network_plus repository](https://github.com/Tmalone1250/network_plus).

| Research checkpoint | Verified or documented progress |
| --- | --- |
| [Orchestration baseline — LAB-DAI-000](https://github.com/Tmalone1250/ai-defense-research/blob/main/docs/labs/LAB-DAI-000.md) | Raspberry Pi-hosted n8n, cloud inference and preliminary synthetic SOC triage; formal model evaluation pending |
| [v0.2.0 — MainHQ baseline](https://github.com/Tmalone1250/ai-defense-research/commit/4dc774d860e2d8d262682f50ea73faacce9f6c38) | Five departmental networks; 29/29 endpoint connectivity tests; post-restart recovery |
| [v0.3.0 — Campus-wide expansion](https://github.com/Tmalone1250/ai-defense-research/commit/7998a834b16c1f6c6b826894e3ed70795a305b35) | Eleven departmental subnets; 125/125 connectivity tests (625/625 ICMP replies) before and after five-router restart |
| [v0.4.0 — Campus services](https://github.com/Tmalone1250/ai-defense-research/blob/main/docs/labs/LAB-GNS3-001.md) | Centralized DHCP/DNS, three DHCP relays and intranet; 11/11 temporary DHCP tests; 13 DHCP assignments persisted through server restart |
| [v0.5.0 — Identity infrastructure](https://github.com/Tmalone1250/ai-defense-research/blob/main/docs/research/v0.5.0-field-note.md) | Verified LDAPS, three routed Linux PAM identities, 19 persistent directory records and deterministic read-only evidence replay |

| [v0.6.0 — Security policy enforcement](https://github.com/Tmalone1250/ai-defense-research/pull/4) | Distributed stateful default-deny segmentation; 234 validation checks including 131 intentional denials |
| [v0.7.0 — Centralized security telemetry](https://github.com/Tmalone1250/ai-defense-research/blob/main/docs/research/v0.7.0-field-note.md) | TLS-protected telemetry API, SQLite retention, deduplication and bounded 60-second collection |
| [v0.8.0 — Controlled detection scenarios](https://github.com/Tmalone1250/ai-defense-research/blob/main/docs/research/v0.8.0-field-note.md) | Seven live scenarios and one sanitized fixture; seven deterministic rules; 8 TP, 48 TN, zero FP/FN across 56 controlled evaluation units |

**Current infrastructure:** 37 nodes, 45 links, five FRRouting routers and eleven departmental subnets. Identity infrastructure, distributed security enforcement, centralized telemetry and deterministic detection evaluation are implemented. The controlled evaluation achieved precision and recall of 1.0; this is not evidence of production generalization. Measured mean detection latency of 4.457 seconds uses explicitly triggered collection, not scheduled polling.

### Research Initiatives

| Initiative | Research focus |
| --- | --- |
| [R-001 — Network Intelligence Agent](https://trevormalone.dev/research/network-intelligence-agent) | Read-only topology, routing, telemetry and identity correlation; initial research priority |
| [R-002 — AI Network Anomaly Detection](https://trevormalone.dev/research/ai-network-anomaly-detection) | Network baselines, recovery fixtures and anomaly evaluation |
| [R-003 — AI-Assisted Security Operations](https://trevormalone.dev/research/ai-assisted-security-operations) | Evidence-grounded SOC triage and analyst assistance |
| [R-004 — Cyber Threat Intelligence Agents](https://trevormalone.dev/research/cyber-threat-intelligence-agents) | Public advisory enrichment and defensive context |
| [R-005 — Agentic Network Defense Framework](https://trevormalone.dev/research/agentic-network-defense-framework) | Coordinated defensive agents, deterministic policy validation and human authorization |

The campus is a controlled network security research testbed, not a completed autonomous AI defense system. The next milestone is read-only n8n investigation orchestration and mock-first model integration. Live AI performance remains unverified. Same-subnet enforcement coverage is limited, full-campus rollback remains unvalidated, and controlled detection results do not establish performance on unseen or noisy production traffic.

All research is restricted to owned or explicitly authorized laboratory environments, reproducible experiments and evidence-based evaluation.

## Technical Skills

### Networking & Infrastructure

- TCP/IP, OSI model and IPv4 subnetting
- VLANs, IEEE 802.1Q trunking and SVIs
- Inter-VLAN routing and OSPF
- DNS, DHCP and network troubleshooting fundamentals
- Cisco IOS and Cisco Packet Tracer

### Security

- Network segmentation
- Extended access control lists
- Security policy validation
- Access control and least-privilege principles
- Technical auditing and troubleshooting

### Software & Artificial Intelligence

- Python, JavaScript and TypeScript
- FastAPI, React and Node.js
- AI agents and multi-agent architectures
- REST APIs and system integration
- SQL, Docker, Linux and Git

## Selected Software Engineering Projects

| Project | Description |
| --- | --- |
| [Leno AI](https://github.com/Tmalone1250/lenoai) | Modular multi-agent framework designed for task orchestration and extensible AI system integration. |
| [Alchemy Guild](https://github.com/Tmalone1250/alchemy-guild) | Previous full-stack blockchain engineering project demonstrating decentralized application architecture and project leadership. |
| [Engineering Portfolio](https://trevormalone.dev) | Professional portfolio documenting engineering projects, technical labs and research initiatives. |

## Professional Development

- CompTIA A+ — In Progress
- CompTIA Network+ (N10-009) — In Progress
- Alta Labs Altitude 1000 — Completed
- Full-Stack Developer Certification
- AI Developer Certification

## Professional Interests

Network Operations • Network Engineering • Cybersecurity • Technical Support • Defensive AI • Security Research

## Connect

- Portfolio: [trevormalone.dev](https://trevormalone.dev)
- LinkedIn: [Trevor Malone](https://www.linkedin.com/in/trevor-malone-dev)
- Location: Austin, Texas

---

*Build. Validate. Document. Improve.*

**The Mission.**
