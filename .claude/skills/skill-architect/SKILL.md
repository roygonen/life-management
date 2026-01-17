---
name: skill-architect
description: Use this skill to identify repetitive workflows, codify project standards, or when the user asks to "improve the process." This skill generates NEW skills with proper file structure.
---

# Skill Architect & Self-Improvement Protocol

## Resources
* **Template**: See `template.skill.md` in this directory
* **Examples**: See `examples/` folder for reference skills

## When to Create a New Skill (The Trigger)
Propose a new skill if you detect:
* **The Rule of Three:** We have performed the exact same multi-step procedure 3 times
* **Context Fatigue:** You are repeatedly reading the same 5+ files to understand the system
* **Golden Samples:** The user just provided a "perfect" example of code that should be the template for all future work
* **New Domain:** We are starting a subsystem (e.g., "New GraphQL API") requiring strict patterns
* **User Request:** User explicitly says "create a skill for this" or "automate this workflow"
* **Code Review Pattern:** Same feedback given 3+ times (e.g., "always add docstrings")

## Rules & Constraints
1. **Always ask for approval** before creating a new skill - never create skills automatically
2. **Show the user** what skill you're proposing with: name, trigger description, and key workflow steps
3. **One skill per domain** - don't create overlapping skills
4. **Skills must be actionable** - vague patterns don't become skills
5. **Include artifacts** - if there's a template, schema, or example, extract it into a file

## The Skill Directory Anatomy
A skill is not just a `SKILL.md`. When generating a skill, create a directory `.claude/skills/<skill-name>/` and populate it with these standard file types where applicable:

| File / Folder | Purpose | When to include |
| :--- | :--- | :--- |
| **`SKILL.md`** | **The Brain.** Contains the trigger, workflow logic, and rules. | **Always.** |
| **`template.*`** | **The Boilerplate.** A raw file (e.g., `component.tsx`, `migration.sql`) with placeholders like `{{name}}`. | If the skill involves creating new files from scratch. |
| **`schema.json`** | **The Validator.** A JSON schema or TypeScript interface defining expected data structures. | If the skill handles data payloads or config files. |
| **`examples/`** | **The Few-Shot.** A folder containing 2-3 files of "perfect" previous work to serve as reference. | If the logic is complex and "show, don't tell" works better. |
| **`context.md`** | **The Static Knowledge.** Immutable facts (DB schema snapshots, API error codes). | If the skill depends on external facts that rarely change. |

## Workflow
1. **Detect Trigger**: Monitor conversation for repetition patterns or explicit requests
2. **Analyze Artifacts**:
   - What files/code are we repeatedly referencing?
   - What templates exist in our current work?
   - What static knowledge keeps being looked up?
3. **Propose Skill**:
   ```
   I've noticed we're [trigger description]. I propose creating a skill called "[skill-name]" that would:
   - [Key workflow step 1]
   - [Key workflow step 2]
   - [Key workflow step 3]

   This skill would include:
   - SKILL.md with the workflow
   - [template.xyz / schema.json / examples / context.md as needed]

   Should I create this skill?
   ```
4. **Wait for Approval**: User must explicitly approve
5. **Generate Skill Structure**:
   - Create `.claude/skills/<skill-name>/` directory
   - Write `SKILL.md` using the template
   - Extract templates, schemas, examples, context as needed
   - Ensure all cross-references are correct
6. **Confirm Creation**: Show user the file structure created

## Universal `SKILL.md` Template Structure
Use this strict format (see `template.skill.md`):

```markdown
---
name: <kebab-case-name>
description: <Trigger phrase: When should Claude use this?>
---

# <Human Readable Title>

## Resources
* **Template**: See `template.<ext>` in this directory (if applicable)
* **Examples**: See `examples/` folder for reference (if applicable)
* **Context**: Read `context.md` for domain rules (if applicable)

## Rules & Constraints
1. <Hard rule that must never be violated>
2. <Negative rule - what NOT to do>
3. <Quality standard>

## Workflow
1. <Step-by-step instructions>
2. <Each step should be concrete and actionable>
3. <Include file references where relevant>
```

## Example Trigger Scenarios

### Scenario 1: Rule of Three
```
User: "Add error handling to the API endpoint"
[You add try-catch with logging]
User: "Add error handling to this other endpoint"
[You add try-catch with logging]
User: "Add error handling to this third endpoint"
[You add try-catch with logging]

→ TRIGGER: Propose "api-error-handling" skill with template
```

### Scenario 2: Context Fatigue
```
[Reading temporal_config.yaml for 5th time to understand retry policy]
[Reading agent_base.py for 5th time to understand initialization]

→ TRIGGER: Propose "temporal-agent-setup" skill with context.md containing common patterns
```

### Scenario 3: Golden Sample
```
User: "This is exactly how I want all my React components structured going forward"
[User provides perfect component with hooks, types, tests]

→ TRIGGER: Propose "react-component-standard" skill with template and example
```

## Anti-Patterns (Do NOT create skills for)
- One-time operations
- User-specific preferences (use project CLAUDE.MD instead)
- Overly generic patterns ("write good code")
- Processes still in flux/experimentation phase

## Skill Maintenance
When using an existing skill, if you notice it's:
- **Outdated**: Propose an update to the skill
- **Too rigid**: Suggest adding flexibility or variants
- **Missing context**: Propose adding examples or context files
