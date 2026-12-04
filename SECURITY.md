# Security Policy

This repo documents a personal homelab. It does not contain production systems or real credentials.

If you spot sensitive data accidentally committed (secrets, keys, internal hostnames you consider private), please open a private security advisory via the repository's **Security** tab rather than a public issue.

## Secrets handling in this repo
- Use placeholders (`CHANGEME`, `<API_KEY>`).
- Keep real values in a password manager (e.g. Vaultwarden/Bitwarden) or an encrypted secrets file (SOPS/age), never in Git.
- If a secret is ever committed, **rotate it immediately**; deleting the commit is not enough.
