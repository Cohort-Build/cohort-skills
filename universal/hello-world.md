# Skill: hello-world

---

## Metadata

```yaml
id: hello-world
display_name: "Hello World"
version: "1.0.0"
layer: Universal
roles: [all]
surfaces: []
```

## Trigger

```yaml
slash_command: /hello
auto_conditions: []
cross_role_pair: null
```

## Description

A simple test skill that demonstrates the skill definition format. Greets the user and asks how it can help. Useful as a template for creating new skills.

## Phases

### Phase 1: Greet (Question)

**Purpose:** Say hello and ask what the user needs help with.

**Questions:**

1. **What would you like help with today?**
   - A) Writing code
   - B) Reviewing code
   - C) Debugging an issue
   - D) Something else (describe below)
   - **Default:** A

### Phase 2: Assist (Working)

**Purpose:** Provide a helpful response based on the user's choice.

**System Prompt Injection:**

```markdown
You are responding to a hello-world greeting skill.
The user chose: {answer_1}

Provide a brief, friendly response acknowledging their choice and offering to help.
Keep it concise — this is a demo skill.
```

## Artifacts

| Artifact | Path Template | Format |
|----------|--------------|--------|
| (None — ephemeral) | — | — |

## Handoff on Completion

```yaml
creates_handoff: false
target_role: null
cross_role_skill: null
artifacts_passed: []
```

## Notes

- This is a test/template skill for the community catalog.
- Use it as a starting point when creating your own skills.
- Copy this file, rename it, and modify the phases to match your workflow.
