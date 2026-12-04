# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, supply-chain concern, dependency issue, or privacy regression in any **CommonsCraft Software** repository:

- **Email:** `commonscraftsoftware@gmail.com` with `[SECURITY]` in the subject line.
- **GitHub Private Vulnerability Reporting:** Use the repository's **Security -> Report a vulnerability** tab where enabled.

Please include clear reproduction steps, affected repository/version, and minimal proof-of-concept details.

## External Pull Request Verification Policy

All community pull requests are reviewed statically (`package.json`, `.csproj`, `pyproject.toml`, install hooks, network/filesystem calls, and CI workflows) and executed strictly inside an isolated, secret-free sandbox environment before any merge consideration.
