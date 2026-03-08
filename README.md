# Skill Factory for Hermes Agent

Give it a domain, it builds a skill.

## How it works

Spawns 3 parallel subagents to research a domain from different angles:
- Agent 1: tools, frameworks, workflows
- Agent 2: failure patterns, anti-patterns, incidents
- Agent 3: best practices, checklists, automation

Then synthesizes everything into a complete SKILL.md automatically.

## Install
```bash
cp skill-factory/SKILL.md ~/.hermes/skills/skill-factory/SKILL.md
```

## Usage

Just tell Hermes:
- "create a skill for Kubernetes"
- "run skill factory on DevOps"
- "build me a skill about React"

Hermes will spawn the subagents, research the domain, and save the skill automatically.

## Built for

Hermes Agent Hackathon — NousResearch
