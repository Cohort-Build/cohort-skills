# Cohort Skills

Community-contributed skill definitions for [Cohort](https://github.com/Cohort-Build/cohort), the multi-agent AI coding assistant.

## What Are Skills?

Skills are structured, multi-phase workflows that guide Cohort's AI agents through specific tasks. Each skill is defined as a Markdown file with YAML metadata, and includes phases (Question, Working, Review, Whiteboard), triggers, and handoff rules.

Skills make agents more effective by giving them repeatable, tested workflows instead of relying on ad-hoc prompting.

## How to Install Skills

Skills from this catalog are available directly in Cohort's Settings > Skills > Catalog tab. Browse, preview, and install with one click.

## Contributing a Skill

We welcome community contributions! Here's how:

### 1. Choose a Category

Place your skill in the appropriate directory:

| Directory | For skills used by | Example |
|-----------|-------------------|---------|
| `universal/` | All agent roles | brainstorm, help, status |
| `dev/` | Developer agents | implement, refactor, debug |
| `pm/` | Product Manager agents | gather-requirements, prioritize |
| `lead/` | Lead/Architect agents | architect, code-review, contract-design |
| `test/` | Test Engineer agents | test-plan, write-tests, regression-check |
| `qa/` | QA agents | scenario-run, accessibility-audit, signoff |
| `cross-role/` | Triggered by handoffs between roles | spec-review, test-handoff |

### 2. Write Your Skill

Every skill `.md` file must follow this structure:

```markdown
# Skill: your-skill-name

---

## Metadata

```yaml
id: your-skill-name
display_name: "Your Skill Name"
version: "1.0.0"
layer: RoleSpecific        # Universal, RoleSpecific, or CrossRole
roles: [dev]               # Which roles can use this skill
surfaces: []               # [] for chat-only, [whiteboard] for visual output
```

## Trigger

```yaml
slash_command: /your-skill
auto_conditions:
  - "Description of when this skill auto-activates"
cross_role_pair: null      # or [SourceRole, TargetRole] for cross-role skills
```

## Description

A clear description of what this skill does and when to use it.

## Phases

### Phase 1: Phase Name (Question|Working|Review|Whiteboard)

**Purpose:** What this phase accomplishes.

Phase content goes here...

## Handoff on Completion

```yaml
creates_handoff: false
target_role: null
artifacts_passed: []
```
```

### 3. Test Your Skill

Before submitting:
- Verify your skill parses correctly (the CI will check this automatically)
- Ensure all required sections are present: Metadata, Trigger, Description, Phases, Handoff
- Check that phase types are valid: `Question`, `Working`, `Review`, or `Whiteboard`
- For Working phases, include a `**System Prompt Injection:**` section with a markdown code block

### 4. Submit a Pull Request

1. Fork this repository
2. Create a branch: `git checkout -b add-my-skill`
3. Add your skill `.md` file to the appropriate category directory
4. Push and open a PR
5. The CI validator will automatically check your skill's structure
6. A maintainer will review and merge

### What Makes a Great Skill?

- **Clear purpose** — solves a specific, common problem
- **Good system prompts** — Working phase injections should be detailed and actionable
- **Thoughtful questions** — Question phases should have multiple choice options with defaults
- **Appropriate scope** — one skill, one workflow. Don't try to do everything.
- **Tested** — you've actually used the skill and it produces good results

## Skill Definition Reference

### Phase Types

| Type | Purpose | Features |
|------|---------|----------|
| **Question** | Gather information from user | Options with labels/values/defaults |
| **Working** | Agent executes a task | System prompt injection, step tracking |
| **Review** | User reviews output | Approve/Revise/Reject actions |
| **Whiteboard** | Visual canvas display | HTML content rendered in whiteboard surface |

### Surfaces

| Surface | Value | Description |
|---------|-------|-------------|
| Chat only | `surfaces: []` | Skill uses only the chat interface |
| Whiteboard | `surfaces: [whiteboard]` | Skill can display HTML visual content |

### Handoff Modes

| Mode | Value | Description |
|------|-------|-------------|
| No handoff | `creates_handoff: false` | Skill completes without handing off |
| Always handoff | `creates_handoff: true` | Always hands off to `target_role` |
| Conditional | `creates_handoff: conditional` | Handoff depends on verdict |

## Community Guidelines

- **Be respectful** in PR reviews and discussions
- **Quality over quantity** — one well-crafted skill is better than ten mediocre ones
- **Document your skills** — clear descriptions help users decide if a skill is right for them
- **Test before submitting** — don't submit skills you haven't tried
- **Iterate** — improve existing skills rather than creating duplicates

## License

MIT License. By contributing, you agree that your contributions will be licensed under MIT.
