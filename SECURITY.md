# Security Policy

## Supported Versions
Security fixes are applied to the latest state of the default branch (`main`).

## Reporting a Vulnerability
Please report security issues privately using GitHub Security Advisories for `TDPBlog` rather than opening a public issue. Include reproduction steps, affected commit/version, and expected impact.

## Secret & Dependency Hygiene
- Never commit secrets, tokens, private keys, or environment files.
- Automated secret scanning is enforced with `gitleaks`.
