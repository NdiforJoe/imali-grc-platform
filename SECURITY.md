# Security Policy

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Report privately via GitHub: **Security → Report a vulnerability** on this repository.
I aim to acknowledge reports within 5 working days.

## Scope

This is a portfolio project for a **fictional** company (Imali Rails). It contains:
- no real personal information, customer data, or production credentials
- infrastructure deployed only to cloud accounts I own, torn down when not in use

In scope: secrets accidentally committed, insecure defaults in the Terraform,
CI/CD workflow weaknesses, and dependency vulnerabilities.

## Controls applied to this repository

- Pre-commit secret scanning (gitleaks)
- GitHub secret scanning with push protection
- Branch protection on `main` (pull requests required, no force pushes)
- Dependabot alerts and security updates
