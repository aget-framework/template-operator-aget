# Template: Operator Agent

> Maintain system health with incident handling and operational playbooks

**Version**: v3.40.2 | **Archetype**: Operator | **Skills**: 41 installed; 29 required universal

---

## Why Operator?

The Operator archetype ensures **operational reliability** for systems and services. Unlike development-focused agents, operator agents specialize in:

- **Incident response** — Handle issues with structured triage, investigation, and resolution
- **Playbook execution** — Run standard operating procedures with tracking and verification
- **System health** — Maintain operational continuity through proactive monitoring

**For evaluators**: If you need an AI that can handle incidents methodically and execute operational procedures reliably, the Operator archetype brings SRE discipline to your workflow.

**Domain knowledge that compounds**: Operator agents build persistent understanding of your operational environment — recurring incidents, effective runbooks, system dependencies, and resolution patterns. Unlike tools that start fresh each session, your agent accumulates operational context that makes each incident response faster and each playbook execution more reliable.

---

## Skills

Operator agents come with **2 archetype-specific skills** plus the universal AGET skills.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-handle-incident** | Handle incidents with structured triage, impact assessment, and resolution tracking. Documents timeline and actions. |
| **aget-run-playbook** | Execute operational playbooks with step verification and rollback options. Tracks completion and exceptions. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Operator agents use a **formal vocabulary** of 7 concepts organized into 2 clusters:

| Cluster | Concepts |
|---------|----------|
| **Incident Management** | Incident, Severity, Resolution, Timeline |
| **Operations** | Playbook, Step, Runbook |

This vocabulary enables precise communication about operational activities.

See: [`ontology/ONTOLOGY_operator.yaml`](ontology/ONTOLOGY_operator.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-operator-aget.git my-operator-agent
cd my-operator-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-operator-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-handle-incident`: Respond to an incident
- `/aget-run-playbook`: Execute operational procedure

---

## What Makes Operator Different

| Aspect | Ad-hoc Response | Operator Agent |
|--------|----------------|----------------|
| **Incidents** | Reactive chaos | Structured triage and resolution |
| **Procedures** | Manual steps | Verified playbook execution |
| **Documentation** | Post-hoc | Real-time timeline |
| **Rollback** | Improvised | Planned reversion paths |
| **Domain memory** | Starts fresh each session | Accumulates operational expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Operator |
| **Skills** | 41 installed (29 required universal + 12 additional); see `.claude/skills/` |
| **Ontology** | 7 concepts, 2 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Worker](https://github.com/aget-framework/template-worker-aget)** | Task execution |
| **[Developer](https://github.com/aget-framework/template-developer-aget)** | Code and build processes |
| **[Supervisor](https://github.com/aget-framework/template-supervisor-aget)** | Fleet coordination |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
