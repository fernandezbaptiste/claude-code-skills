---
name: skill-creator
description: >
  Creates and updates Claude Code skills by writing YAML frontmatter, structuring SKILL.md
  content, defining trigger conditions, bundling scripts/references/assets, and packaging
  for distribution. Handles inline vs fork context decisions, sanitization review, and
  security scanning. Use when the user wants to create a skill, write a SKILL.md, build
  a new capability, update an existing skill, teach Claude a new workflow, or extend
  Claude with specialized knowledge.
license: Complete terms in LICENSE.txt
---

# Skill Creator

## Skill Structure

```
skill-name/
├── SKILL.md              # Required: YAML frontmatter + markdown instructions
├── scripts/              # Optional: executable code (Python/Bash)
├── references/           # Optional: documentation loaded into context as needed
└── assets/               # Optional: files used in output (templates, images)
```

#### SKILL.md Frontmatter

The `name` and `description` in YAML frontmatter determine when Claude uses the skill. Be specific about what the skill does and when to use it.

Key fields: `name`, `description` (recommended), `context` (set to `fork` for subagent execution), `agent`, `argument-hint`. `$ARGUMENTS` placeholder is replaced with user input after the skill name.

**Critical decision:** Skills needing Task/Skill tools must be **inline** (no `context`). Single focused tasks should use `context: fork`.

For full frontmatter reference, inline vs fork decision guide, composability rules, and invocation control matrix, see [references/frontmatter_and_context.md](references/frontmatter_and_context.md).

#### Bundled Resources

| Directory | Purpose | When to include |
|-----------|---------|-----------------|
| `scripts/` | Executable code (Python/Bash) | Same code rewritten repeatedly or deterministic reliability needed |
| `references/` | Documentation loaded into context as needed | Schemas, API docs, domain knowledge. Keeps SKILL.md lean |
| `assets/` | Files used in output (not loaded into context) | Templates, images, boilerplate code |

**Privacy rules for public skills:** No absolute paths, personal usernames, company names, or environment-specific paths. Use relative paths only (`scripts/example.py`, `references/guide.md`).

**Versioning:** No version numbers or changelogs in SKILL.md. Versions are tracked in marketplace.json.

### Key Principles

- **Progressive disclosure:** Metadata (~100 words) is always in context. SKILL.md body loads when triggered (<5k words). Bundled resources load as needed
- **Before creating/updating skills**, retrieve Anthropic's best practices: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md
- **Never edit skills in `~/.claude/plugins/cache/`** — that's a read-only cache. Always edit the source repository

## Skill Creation Process

Follow these steps in order, skipping only when clearly not applicable.

### Step 1: Understand Usage Patterns

Gather concrete examples of how the skill will be used. Ask: what functionality should it support? What would a user say to trigger it? Conclude when usage patterns are clear.

### Step 2: Plan Reusable Contents

For each usage example, identify what scripts, references, and assets to bundle:

| Task risk | Freedom level | Example |
|-----------|---------------|---------|
| High (many valid approaches) | Text instructions | Code reviews, troubleshooting |
| Medium (preferred patterns) | Pseudocode with parameters | API integrations, data workflows |
| Low (fragile, sequence matters) | Exact scripts | PDF rotation, database migrations |

### Step 3: Initialize the Skill

For new skills, run the init script to generate the template structure:

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

Skip if updating an existing skill.

### Step 4: Edit the Skill

Focus on information that is beneficial and non-obvious to Claude. Write using **imperative/infinitive form** (verb-first instructions).

1. Implement the reusable resources from Step 2 (`scripts/`, `references/`, `assets/`). Delete unused example files
2. Name reference files self-descriptively: `api_endpoints.md` not `reference.md`
3. Complete SKILL.md answering: what does it do, when to use it, how to use bundled resources
4. When updating existing skills, scan all reference files for needed updates

### Step 5: Sanitization Review (Optional)

For skills extracted from business projects, ask the user before proceeding. Load [references/sanitization_checklist.md](references/sanitization_checklist.md) for detailed guidance. Replace business-specific content (product names, person names, internal paths) with generic terms.

### Step 6: Security Review

```bash
python scripts/security_scan.py <path/to/skill-folder>           # Required before packaging
python scripts/security_scan.py <path/to/skill-folder> --verbose  # Additional checks
```

Detects hardcoded secrets (via gitleaks), personal information, and unsafe code patterns. Exit code `0` = clean, `1` = high severity, `2` = critical (must fix). Requires gitleaks (`brew install gitleaks`).

### Step 7: Package the Skill

```bash
scripts/package_skill.py <path/to/skill-folder>          # Validates then packages
scripts/package_skill.py <path/to/skill-folder> ./dist    # Custom output directory
```

Validates frontmatter, naming, description quality, and path reference integrity (all referenced files must exist). Creates a distributable zip on success.

### Step 8: Update Marketplace

Add or update the entry in `.claude-plugin/marketplace.json` with name, description, version (semver), category, keywords, and skills path.

### Step 9: Iterate

Use the skill on real tasks, observe struggles, update SKILL.md or resources. Only add what solves observed problems.
