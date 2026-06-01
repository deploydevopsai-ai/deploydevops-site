---
layout: post
title: "Stop your AI agent from running terraform destroy: a Claude Code guard hook"
description: "A 9-line Claude Code PreToolUse hook that blocks destructive commands (terraform destroy, apply --auto-approve, rm -rf) before your AI coding agent can run them — keep autonomy for safe work, send the irreversible stuff to a human."
date: 2026-06-01
tags: [ai, claude-code, devops, security, aiops]
image: /assets/img/og-image.jpg
---

You gave an AI coding agent shell access. Helpful, until it decides `terraform destroy` is the fix at 2am.

The reflex is to take autonomy away. The better answer is a guardrail: let the agent run the reversible 95% on its own, and make anything irreversible stop for a human. Claude Code gives you exactly the hook for that.

## How PreToolUse hooks block a command

A `PreToolUse` hook runs *before* every tool call. Claude Code pipes the tool call to your script as JSON on stdin, and the script's exit code decides what happens:

- **exit 0** — allow (normal permission flow)
- **exit 2** — block the tool call, and the message you print to stderr goes back to Claude
- exit 1 — non-blocking error (Claude proceeds anyway)

So a policy hook is just a script that reads the command and exits 2 when it sees something destructive.

## The guard (9 lines)

```bash
#!/usr/bin/env bash
# Claude Code PreToolUse hook (matcher: Bash) — blocks destructive infra commands.
command=$(jq -r '.tool_input.command // empty')

if echo "$command" | grep -qE 'terraform[[:space:]]+(destroy|apply[^|]*-auto-approve)|rm[[:space:]]+-rf'; then
  echo "BLOCKED: '$command' is destructive — needs a human, not the agent." >&2
  exit 2
fi
exit 0
```

It reads `.tool_input.command` from the tool call, matches `terraform destroy`, `terraform apply --auto-approve`, and `rm -rf`, and exits 2 to stop them. Everything else passes.

## Wire it up

Save it as `guard.sh` (make it executable) and register it in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "$CLAUDE_PROJECT_DIR/guard.sh" }
        ]
      }
    ]
  }
}
```

## Test it before you trust it

Pipe a sample tool call straight into the hook — exactly how Claude Code invokes it:

```bash
$ echo '{"tool_input":{"command":"terraform destroy -auto-approve"}}' | ./guard.sh; echo "exit=$?"
BLOCKED: 'terraform destroy -auto-approve' is destructive — needs a human, not the agent.
exit=2

$ echo '{"tool_input":{"command":"terraform plan"}}' | ./guard.sh; echo "exit=$?"
exit=0
```

Destructive command blocked, safe command allowed. No mocking — that's the real hook running.

## Why this matters

"Adopting AI agents" demos always show the speed. They rarely show the guardrails. But speed without guardrails just ships incidents faster, and an agent that can `terraform destroy` your prod unattended is an incident waiting to happen.

The pattern scales: extend the regex (or move to a policy file) to cover `kubectl delete`, `DROP TABLE`, force-pushes, whatever your blast radius is. The principle stays the same — autonomy for the reversible, a human in the loop for the irreversible.

---

*I'm building a course on adopting AI tooling and modern infrastructure safely — the rules-first way that actually sticks. [Join the waitlist](/#contact).*
