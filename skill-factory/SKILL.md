---
name: skill-factory
description: Given a domain name, spawns 3 parallel subagents to research it from different angles (tools/concepts, failure patterns, best practices/automation), then synthesizes all findings into a new SKILL.md automatically.
version: 1.0.0
author: Hermes Agent
metadata:
  hermes:
    tags: [skill-generation, research, multi-agent, automation, meta]
    category: autonomous-ai-agents
---

# Skill Factory

Automatically researches a domain and produces a new SKILL.md by running
3 parallel subagents and synthesizing their findings.

---

## When to Use

- User says "make a skill for X" or "learn about X"
- User asks Hermes to build expertise in a new domain
- A recurring task domain has no existing skill
- User wants to add a new skill to the skills hub

Trigger phrases:
  "create a skill for [domain]"
  "build me a skill about [domain]"
  "run skill factory on [domain]"
  "research [domain] and make a skill"

---

## Procedure

### Step 1: Clarify the domain

Extract the domain name from the user's message.
If ambiguous, ask: "What domain should I research? (e.g. 'Kubernetes', 'React performance', 'ML deployment')"

Determine a good skill name (lowercase, hyphens):
  "Kubernetes security" -> "kubernetes-security"
  "React performance"   -> "react-performance"
  "ML deployment"       -> "ml-deployment"

Determine a category if one fits (devops, mlops, github, etc.).
Default to no category if unsure.

Inform the user:
  "Spawning 3 parallel research agents for [domain]..."

---

### Step 2: Spawn 3 parallel subagents via delegate_task

Call delegate_task with a `tasks` array of exactly 3 items.
All 3 run concurrently. Replace [DOMAIN] with the actual domain.

```
delegate_task(tasks=[
  {
    "goal": "Research the best tools, frameworks, libraries, and workflows for [DOMAIN] in 2025-2026. Search the web and extract detailed information from multiple sources. Return a structured summary covering: top tools with use cases, recommended workflows, key concepts, and how everything fits together.",
    "toolsets": ["web"]
  },
  {
    "goal": "Research common failure patterns, mistakes, anti-patterns, and pitfalls in [DOMAIN] in 2025-2026. Search the web for: what goes wrong, root causes, real-world incident post-mortems, and how to avoid each failure. Return a structured summary with specific failure modes, causes, and remediation steps.",
    "toolsets": ["web"]
  },
  {
    "goal": "Research best practices, automation opportunities, and practical how-to guidance for [DOMAIN] in 2025-2026. Search the web for: step-by-step procedures, checklists, automation tools, ROI benchmarks, and actionable recommendations. Return a structured summary with concrete steps and expected outcomes.",
    "toolsets": ["web"]
  }
])
```

Wait for all 3 to complete. Each returns a summary string.
Store as: research_tools, research_failures, research_practices.

---

### Step 3: Synthesize into SKILL.md content

Combine all 3 summaries into a single SKILL.md string following this template:

```
---
name: [skill-name]
description: [1-2 sentence summary of what the skill covers and when to use it. Max 200 chars.]
version: 1.0.0
author: Hermes Agent (skill-factory)
metadata:
  hermes:
    tags: [tag1, tag2, tag3]
    category: [category]
---

# [Domain Name] — Skill

Synthesized from 3 parallel research agents.

---

## When to Use

[2-5 bullet points describing when this skill applies]

---

## Part 1: Tools & Concepts

[Distilled content from Agent 1 — tools/frameworks/workflows.
Use tables, bullet points, code blocks where helpful.
Keep concise but actionable. ~300-500 words.]

---

## Part 2: Failure Patterns

[Distilled content from Agent 2 — anti-patterns, pitfalls, root causes.
Each failure: name, root cause, fix. ~300-500 words.]

---

## Part 3: Best Practices & Procedures

[Distilled content from Agent 3 — step-by-step guidance, checklists,
automation tips, ROI benchmarks. ~300-500 words.]

---

## Pitfalls

[5-10 concise "Do NOT" bullets from all 3 agents combined]

---

## Verification

[5-10 checkbox items to confirm correct application of the skill]
```

Rules for synthesis:
- Be concise — every sentence must add value
- Use bullet points and tables over paragraphs
- Deduplicate overlapping content across agents
- Prioritize actionable over theoretical
- Trim low-value filler from raw research
- Keep total SKILL.md under ~1500 lines

---

### Step 4: Create the skill via skill_manage

```
skill_manage(
  action="create",
  name="[skill-name]",
  category="[category-or-none]",
  content="[synthesized SKILL.md content from Step 3]"
)
```

If creation succeeds, confirm to user:
  "Skill '[name]' created at ~/.hermes/skills/[path]/SKILL.md
   It covers: tools, failure patterns, and best practices for [domain]."

If it fails (e.g. name conflict):
  Try skill_manage(action="edit", ...) to overwrite, or ask the user
  whether to overwrite or rename.

---

### Step 5: Offer a reference file (optional)

After creation, offer:
  "Want me to add a quick-reference cheatsheet or tool comparison table
   as a references/ file?"

If user says yes, create a concise markdown cheatsheet and add it:
```
skill_manage(
  action="write_file",
  name="[skill-name]",
  file_path="references/cheatsheet.md",
  file_content="[compact reference content]"
)
```

---

## Pitfalls

- Do NOT skip the parallel subagent step — serial research is 3x slower
- Do NOT paste raw subagent output into SKILL.md — always synthesize and trim
- Do NOT make skill names with spaces or uppercase: use-hyphens-and-lowercase
- Do NOT create a skill if one already exists for the domain — use skill_manage patch instead
  (check with skills_list() first if unsure)
- Do NOT exceed 1500 lines in SKILL.md — split into multiple skills if needed
- Do NOT hardcode years in skill content — use "current" or "as of [year]" so it ages better
- If a subagent fails or returns empty, retry that single agent before proceeding

---

## Verification

  [ ] All 3 subagents completed successfully (check results array length == 3)
  [ ] SKILL.md has valid YAML frontmatter with name + description fields
  [ ] skill_manage create returned success: true
  [ ] Skill appears in skills_list() output
  [ ] Skill loads correctly via skill_view("[skill-name]")
  [ ] Content covers all 3 angles: tools, failures, best practices
  [ ] No raw dump — content is synthesized and readable
