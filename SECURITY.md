# Security Policy

## Reporting a Vulnerability
If you discover a security vulnerability in **VAYRO**, please **do not** open a public GitHub issue, pull request, or discussion containing exploit details, credentials, or sensitive data.

Instead, report the vulnerability privately using one of the following methods:
1. **GitHub Private Vulnerability Reporting** (if enabled on the repository): use the **Security → Advisories → Report a vulnerability** page on [pepetihemanthkumar-cyber/VAYROFULL](https://github.com/pepetihemanthkumar-cyber/VAYROFULL/security).
2. **Direct contact:** If private vulnerability reporting is not yet enabled, open a brief public issue titled **"Security contact request"** *without* any vulnerability details, reproduction steps, or sensitive data, and wait for the maintainer to provide a private channel.

## What to Include in Your Report
- A clear description of the issue and potential impact
- Affected service/component (e.g., `api-gateway`, `user-service`, `vehicle-service`, `booking-service`, `notification-service`, or `frontend`)
- Steps to reproduce or a minimal proof of concept
- Any suggested remediation (optional)

## Scope
In scope:
- Authentication, JWT handling, Google OAuth verification, and RBAC bypasses
- SQL injection, IDOR, SSRF, XSS, or CSRF issues
- Exposed secrets, misconfigured CORS, or rate-limiting bypasses
- CI/CD workflow or container configuration vulnerabilities

Out of scope:
- Denial-of-service (DoS) testing against live cloud deployments
- Social engineering or physical attacks
- Automated vulnerability scans without verified impact

## Safe Harbor & Secrets Hygiene
- Never commit `.env` files, API keys, JWT signing secrets, database passwords, or SMTP credentials to Git.
- Rotate any credential immediately if it is accidentally exposed.
- For local testing, use `.env.example` and non-production database instances.

## Response Expectations
This project is maintained actively by its owner. Initial acknowledgement is typically provided within **3–5 business days**, followed by triage and a remediation plan based on severity.
