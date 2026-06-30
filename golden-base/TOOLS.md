# TOOLS.md — Local Configuration Template

_Copy this to agents/{agent}/TOOLS.md and fill in per-agent specifics_

## SSH Hosts & Keys

- Example: production-server → 192.168.1.100, user: admin, key: ~/.ssh/prod_key

---

## API Credentials & Keys

- Stored in 1Password (reference, don't paste here)
- Environment variables for CI/CD

---

## Database Connections

- Dev local: sqlite at /data/dev.db
- Production: credentials in 1Password

---

## Deployment Targets

- Staging: Railway via git push
- Production: Manual approval required

---

## Custom Scripts & Aliases

- `deploy-prod` → terraform apply + notify Slack
- `run-tests` → pytest with coverage
- `sync-db` → backup prod, restore to dev

---

## Notes

- Add environment-specific gotchas
- Add common errors and fixes
- Add cost-saving tips
