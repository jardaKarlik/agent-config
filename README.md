# Agent Grid Configuration Repository

Central hub for all AI agent configurations (Claude Code, Cline, OpenClaw).

Synced via n8n to all agents. Contains shared personality, rules, and project knowledge.

## Structure

- **golden-base/** — Universal SOUL, IDENTITY, RULES, TOOLS
- **agents/** — Per-agent mappings and overrides
- **audit/** — Change log and conflict tracking
- **workflows/** — n8n workflow exports

## Three-Layer Model

1. **SOUL** (personality, values, boundaries)
2. **PROJECT_MEMORY** (six permanent files per project)
3. **SESSION_STATUS** (daily session logs)

All agents sync layers 1-2 from here. Layer 3 (sessions) agents create locally.

## Agent-Specific Details

See agents/{agent_name}/README.md for each agent's setup and paths.

---

## n8n Integration

Six workflows manage synchronization:
- WF1: Bootstrap Agent
- WF2: Sync Golden Files (daily)
- WF3: Push Handler (webhook)
- WF4: Semantic Deduplication
- WF5: Audit & Notify
- WF6: Drift Detection

See workflows/ for exported workflow definitions.
