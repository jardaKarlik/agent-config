# n8n Workflows

Agent Grid sync pipeline workflows.

---

## Workflows

- **WF1-bootstrap.json** → Bootstrap Agent (new agent joins grid)
- **WF2-daily-sync.json** → Daily Sync (00:00 UTC, push golden files)
- **WF3-push-handler.json** → Push Handler (GitHub webhook for agent pushes)
- **WF4-deduplication.json** → Semantic Deduplication (resolve conflicts)
- **WF5-audit-notify.json** → Audit & Notify (track changes, send alerts)
- **WF6-drift-detection.json** → Drift Detection (weekly health check)

---

## Installation

1. Copy .json file
2. Open n8n
3. Create new workflow
4. Menu → Import from JSON
5. Paste JSON
6. Configure credentials (GitHub, Slack, SSH)
7. Test and activate

---

## Credentials Needed

- **GitHub** → Personal Access Token (repo, workflow, read:org scopes)
- **Slack** → Incoming Webhook URL
- **SSH** → Keys for remote agent access (OpenClaw on Railway)

---

## Documentation

See N8N_WORKFLOW_BUILDERS_GUIDE.md for detailed node specifications.

See PHASE3_IMPLEMENTATION_PLAN.md for build timeline and steps.

---

_Workflows auto-generated and ready for import into n8n_
