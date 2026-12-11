# Daniel Alfocea (cr0hn)

**MCP & AI agent security · Secure development · AI guardrails · Independent consultant**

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

## Elsewhere

- Book: *Secure MCP. A practical guide for developers, software architects and tech leads*, co-written with Alfonso Muñoz.
- Talks at RSA Conference and OWASP AppSec EU. Founder of Navaja Negra and the OWASP Madrid chapter.
- Web: [danielalfocea.com](https://danielalfocea.com/en/) · LinkedIn: [garciagarciadaniel](https://www.linkedin.com/in/garciagarciadaniel/) · Email: me@danielalfocea.com
