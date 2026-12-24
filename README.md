# Imali GRC Platform

**Compliance-as-code for a fictional South African fintech — one control catalog,
two clouds, six frameworks.**

Imali Rails (Pty) Ltd is a fictional Johannesburg fintech running a card payment
gateway (AWS, Cape Town) and SME lending (Azure, Johannesburg). This repository
builds its GRC engineering platform: controls defined as code, enforced in CI/CD,
monitored daily, and evidenced automatically.

## Why this exists

I come from cloud security and DevOps, where controls live in pipelines and
infrastructure — not in spreadsheets. Most GRC work still runs on documents and
screenshots, so I wanted to show what it looks like when every control is
defined as code, enforced before deployment, and proven by evidence a machine
collected.

I set it in South Africa because that's where I work. POPIA and Joint Standard 2
of 2024 are rarely treated as engineering problems, and most GRC portfolios
assume US frameworks only. I made it multi-cloud because real fintechs are
hybrid, and keeping one control catalog honest across AWS and Azure is where
the actual difficulty lies.

## Frameworks in scope

POPIA · Joint Standard 2 of 2024 (Cybersecurity & Cyber Resilience) · PCI DSS v4.0.1 ·
SOC 2 · ISO/IEC 27001:2022 · NIST SP 800-53 Rev. 5 (Moderate)

## Platform modules

| Module | What it does | Status |
|---|---|---|
| `company/` | Scoping memo, system inventory, data flows, policies | 🟡 In progress |
| `catalog/` | Machine-readable controls mapped across all frameworks, validated in CI | ⚪ Planned |
| `policy-as-code/` | Terraform guardrails that block non-compliant infrastructure | ⚪ Planned |
| `monitoring/` | Daily control checks across AWS + Azure with hashed evidence | ⚪ Planned |
| `conmon/` | Inventory, vulnerability scanning, self-closing POA&M | ⚪ Planned |
| `data-platform/` | Identity + HR + cloud data joined for access reviews | ⚪ Planned |
| `evidence/` | Evidence trust scoring | ⚪ Planned |
| `audit/` | Collect-once audit requests across frameworks | ⚪ Planned |
| `assurance/` | AI-assisted security questionnaires with measured accuracy | ⚪ Planned |

## Repository security

See [SECURITY.md](SECURITY.md). Every control this platform enforces, this repo
applies to itself first.

## How this was built

Built in public, with weekly progress logs in `docs/devlog/` and design decisions
recorded in `docs/adr/`. I used Claude as a pair programmer and tutor; all code was
written, run and reviewed by me.

## Acknowledgements

Inspired by the **Get Hired Month** project series from [AJ Yawn](https://www.linkedin.com/in/ajyawn/) and the
[GRC Engineering Club](https://www.linkedin.com/company/grc-engineering-club/)
([Patreon](https://www.patreon.com/GRCEngineeringClub)). Each module maps
to a real GRC job posting from that series, extended into one connected platform
with a South African regulatory lens.

## Disclaimer

Imali Rails is fictional. All data is synthetic. This is a personal project and is
not affiliated with, or based on the systems of, any current or former employer
or client.

## Author

**Joseph Fonmedig** — Cloud Security & GRC Engineer, Johannesburg
[LinkedIn](https://www.linkedin.com/in/josephfonmedig)
