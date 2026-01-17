# Ralph Wiggum Skill - Quick Start Guide

## Installation Complete! ✅

The Ralph Wiggum skill has been successfully installed in your project at:
`.claude/skills/ralph-wiggum/`

## What is Ralph?

Ralph is a development methodology based on **continuous AI agent loops**. It's a simple `while true` that repeatedly feeds Claude the same prompt, allowing iterative improvement until task completion.

## How to Use

### Basic Command

```bash
/ralph-loop "Your task description" --max-iterations 20 --completion-promise "DONE"
```

### Example: Build a Feature with Tests

```bash
/ralph-loop "Build a Python REST API for todos. Requirements: CRUD operations (GET, POST, PUT, DELETE), input validation, pytest tests with >80% coverage. Output <promise>COMPLETE</promise> when all tests pass." --completion-promise "COMPLETE" --max-iterations 30
```

### How It Works

1. You run `/ralph-loop` ONCE with your task
2. Claude works on the task
3. When Claude tries to exit, the stop hook intercepts it
4. The hook feeds the **SAME PROMPT** back to Claude
5. Claude sees its previous work in files and iterates
6. Loop continues until:
   - Completion promise detected: `<promise>COMPLETE</promise>`
   - Max iterations reached
   - You cancel with `/cancel-ralph`

## Commands

### Start a Loop
```bash
/ralph-loop <prompt> [options]

Options:
  --max-iterations <n>           Stop after N iterations (RECOMMENDED)
  --completion-promise '<text>'  Phrase to signal completion (use quotes)
```

### Cancel Loop
```bash
/cancel-ralph
```

### Monitor Progress
```bash
# View current iteration
grep '^iteration:' .claude/ralph-loop.local.md

# View full state
cat .claude/ralph-loop.local.md
```

## Best Practices

### ✅ DO

- **Always set --max-iterations** as a safety net (prevents infinite loops)
- Write clear, specific task descriptions
- Include verification criteria (tests passing, linting, etc.)
- Use incremental goals for complex tasks
- Include escape hatches in your prompt

### ❌ DON'T

- Don't output false promises to escape the loop
- Don't use for tasks requiring human judgment
- Don't run without max-iterations on uncertain tasks
- Don't use for production debugging

## Example Prompts

### Test-Driven Development
```bash
/ralph-loop "Implement user authentication with JWT. Follow TDD: 1) Write failing tests, 2) Implement feature, 3) Run tests, 4) Fix failures, 5) Repeat until green. Output <promise>ALL TESTS PASS</promise> when done." --completion-promise "ALL TESTS PASS" --max-iterations 25
```

### Multi-Phase Feature
```bash
/ralph-loop "Phase 1: Create database models for User and Post. Phase 2: Add CRUD endpoints. Phase 3: Write integration tests. Phase 4: Add authentication middleware. Output <promise>PHASES COMPLETE</promise> when all phases done with passing tests." --completion-promise "PHASES COMPLETE" --max-iterations 40
```

### Code Quality Improvement
```bash
/ralph-loop "Refactor the finance_agent.py following these rules: 1) Extract functions >50 lines, 2) Add type hints, 3) Run pylint and fix all warnings, 4) Ensure all functions have docstrings. Output <promise>REFACTOR DONE</promise> when pylint score >9.0." --completion-promise "REFACTOR DONE" --max-iterations 15
```

## When to Use Ralph

### Good For:
- Well-defined tasks with clear success criteria
- Tasks requiring iteration (getting tests to pass)
- Greenfield projects
- Automated verification (tests, linters, type checkers)

### Not Good For:
- Tasks requiring human judgment
- One-shot operations
- Unclear success criteria
- Production debugging

## Philosophy

1. **Iteration > Perfection** - Don't aim for perfect first try
2. **Failures Are Data** - Use test failures to guide improvement
3. **Operator Skill Matters** - Success depends on good prompts
4. **Persistence Wins** - Keep trying until success

## Real-World Examples

The Ralph technique has been used to:
- Generate 6 repositories overnight (Y Combinator hackathon)
- Complete a $50k contract for $297 in API costs
- Create an entire programming language over 3 months

## Learn More

- Original technique: https://ghuntley.com/ralph/
- Ralph Orchestrator: https://github.com/mikeyobrien/ralph-orchestrator
- Claude Code Plugin Hub: https://www.claudepluginhub.com/plugins/anthropics-ralph-wiggum-plugins-ralph-wiggum

## Troubleshooting

### Loop won't stop
- Check if completion promise matches exactly (case-sensitive)
- Verify max-iterations is set
- Use `/cancel-ralph` to force stop

### State file corrupted
- Delete `.claude/ralph-loop.local.md`
- Start fresh with `/ralph-loop`

### Scripts not executable
```bash
chmod +x .claude/skills/ralph-wiggum/hooks/stop-hook.sh
chmod +x .claude/skills/ralph-wiggum/scripts/setup-ralph-loop.sh
```
