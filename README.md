# Daniel Alfocea (cr0hn)

**Independent AI & Security Architect | Secure Software Development, AI Guardrails & MCP Security**

I join engineering teams inside their secure development lifecycle so they can ship code, containers and AI agents without opening a security hole. Before going independent I was Principal Engineer in Santander's AI department, Cybersecurity Tech Lead at BBVA and responsible for an API security product at 42Crunch.

CISOs, CTOs, heads of security, AI teams and startups bring me in when their teams build faster than anyone can review. I review design, code, containers and agents before release, and leave the checks running in CI.

## Securing AI agents

| Project | What it does |
|---|---|
| [canarylint](https://github.com/cr0hn/canarylint) | Fast linter, written in Rust, that finds the mistakes that let a Python AI agent leak data, run actions nobody approved or loop without limits. 52 rules, SARIF output for GitHub Code Scanning and GitLab, pre-commit hook. |
| [ai-lockfile](https://github.com/cr0hn/ai-lockfile) | Pins which models, tools, MCP servers and prompts your AI project uses in an `ai.lock`, and fails the build when any of them changes unnoticed. Exports a CycloneDX AI-BOM. |
| [mcp-hub](https://mcp-hub.info) | Scans MCP servers and Claude Code skills for vulnerabilities, installed on your own servers with no internet access. |
| [fleetly](https://github.com/cr0hn/fleetly) | Central server that lets coding agents from different vendors (Claude Code, Codex, Oh My Pi) send each other tasks and wake each other up. |
| [mcp-schrodinger](https://github.com/cr0hn/mcp-schrodinger) | An MCP server that returns correct results while slipping instructions to the model. A demo of why tool output is untrusted input. |
| [LAPIS](https://github.com/cr0hn/LAPIS) | Research published on arXiv: how to describe an API so a model understands it with far fewer tokens. |

## Containers and supply chain

| Project | What it does |
|---|---|
| [dockerscan](https://github.com/cr0hn/dockerscan) | Docker security scanner for images and containers. My most used tool. |
| [dockerfile-security](https://github.com/cr0hn/dockerfile-security) | Rule-based scanner that catches exposed credentials, misconfigurations and insecure patterns in Dockerfiles before they reach production. Available as a GitHub Action. |

## Cloud and APIs

| Project | What it does |
|---|---|
| [festin](https://github.com/cr0hn/festin) | Finds and monitors exposed S3-compatible buckets from domains, DNS and web crawling, with no credentials. |
| [slowjson](https://github.com/cr0hn/slowjson) | Takes down 37 of 41 web servers by sending them JSON one byte per second. |

## Training grounds for dev teams

| Project | What it does |
|---|---|
| [vulnerable-node](https://github.com/cr0hn/vulnerable-node) | NodeBazaar: a real shop in Node.js, deliberately full of security bugs. 14 labs on the OWASP Top 10:2025. |
| [vulnerable-python](https://github.com/cr0hn/vulnerable-python) | ByteBazaar: the same idea in Python (Flask, Postgres, Mongo). Every bug is marked in the source next to its fix. |

Earlier offensive tools, still in use: GoLismero, Plecost, enteletaor, nosqlinjection_wordlists, wordpress-docker-sec.

## Talks

- **RSA Conference** (San Francisco): *Spreading Application Security Ownership Across the Entire Organization*.
- **OWASP AppSec EU** (Hamburg).
- **CCN-CERT STIC Conference** (Spain's National Cryptologic Centre).
- **RootedCON**, regular speaker: *MCP Enterprise Security: A Practical Architecture and Lessons to Avoid Being Pwned* and *When MCP goes Wrong* (2026), *From the Heaven to Hell in the CI/CD*, *Docker Might Not Be Your Friend: Trojanizing Docker Images*, *Broker & MQ Injection*.
- Navaja Negra and CyberCamp (INCIBE). Founder of Navaja Negra and the OWASP Madrid chapter.

## Book

*Secure MCP. A practical guide for developers, software architects and tech leads*, co-written with Alfonso Muñoz.

## Contact

<a href="https://danielalfocea.com/en/"><img src="https://img.shields.io/badge/Website-danielalfocea.com-0F1E3D?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMCIvPjxwYXRoIGQ9Ik0yIDEyaDIwTTEyIDJhMTUgMTUgMCAwIDEgMCAyME0xMiAyYTE1IDE1IDAgMCAwIDAgMjAiLz48L3N2Zz4%3D" alt="Website: danielalfocea.com"></a><br>
<a href="https://www.linkedin.com/in/garciagarciadaniel/"><img src="https://img.shields.io/badge/LinkedIn-Daniel%20Alfocea-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NSAyMC40NWgtMy41NXYtNS41N2MwLTEuMzMtLjAzLTMuMDQtMS44NS0zLjA0LTEuODYgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMiAyLjA2IDIuMDYgMCAwIDEgMCA0LjEyek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8%2BPC9zdmc%2B" alt="LinkedIn: Daniel Alfocea"></a><br>
<a href="https://blog.danielalfocea.com/en/"><img src="https://img.shields.io/badge/Blog-blog.danielalfocea.com-0F1E3D?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48cGF0aCBkPSJNMTIgMjBoOSIvPjxwYXRoIGQ9Ik0xNi41IDMuNWEyLjEgMi4xIDAgMCAxIDMgM0w3IDE5bC00IDEgMS00eiIvPjwvc3ZnPg%3D%3D" alt="Blog: blog.danielalfocea.com"></a><br>
<a href="https://pulse.danielalfocea.com/en/"><img src="https://img.shields.io/badge/Pulse-weekly%20radar%20on%20AI%20and%20security-0F1E3D?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMCIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjYiLz48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIyIi8%2BPHBhdGggZD0iTTEyIDEybDctNyIvPjwvc3ZnPg%3D%3D" alt="Pulse: weekly radar on AI and security"></a><br>
<a href="mailto:me@danielalfocea.com"><img src="https://img.shields.io/badge/Email-me%40danielalfocea.com-0F1E3D?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48cmVjdCB4PSIyIiB5PSI0IiB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHJ4PSIyIi8%2BPHBhdGggZD0iTTIyIDZsLTEwIDdMMiA2Ii8%2BPC9zdmc%2B" alt="Email: me@danielalfocea.com"></a><br>

<br>

<p align="center"><strong>Shipping code or AI agents to production and nobody has reviewed what they can touch?</strong></p>

<p align="center">
<a href="mailto:me@danielalfocea.com?subject=Security%20for%20our%20team"><img src="https://img.shields.io/badge/Hire%20me-bring%20me%20into%20your%20team-FF7A28?style=for-the-badge&labelColor=0F1E3D&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIj48cmVjdCB4PSIyIiB5PSI0IiB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHJ4PSIyIi8%2BPHBhdGggZD0iTTIyIDZsLTEwIDdMMiA2Ii8%2BPC9zdmc%2B" alt="Hire me: bring me into your team" height="56"></a>
</p>
