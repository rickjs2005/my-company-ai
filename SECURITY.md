# Security / Segurança

## Scope

My Company AI is an early-stage, local Windows application. Submit suspected security defects against the current main branch. The application uses a loopback service, a local token, and the Windows user account; it is not a sandbox for agent processes.

## Reporting a vulnerability

Do not disclose a vulnerability or sensitive reproduction publicly. If the repository's Security tab offers **Report a vulnerability**, use that private GitHub reporting form. Otherwise, contact the maintainer privately through the contact information on their [GitHub profile](https://github.com/rickjs2005) and ask for a private reporting channel before sending technical details.

Please include the affected version or commit, reproducible steps with synthetic data, impact, and any suggested mitigation. Never send a real token, password, connection secret, browser profile, unredacted log, local database, or client file. Do not test against other people's installations or real accounts.

## Local safety

- Do not expose the loopback service publicly or weaken token checks.
- Review agents' permission requests and keep project access limited to files they need.
- Use temporary data folders and fake providers when developing or reproducing issues.
- If you suspect that a credential was exposed, revoke it at the provider and keep diagnostic copies private.
