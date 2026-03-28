# Agent Teams

Think in teams, not prompts.

---

Your single agent has a ceiling. You've felt it. The context window fills with noise from earlier tasks. Independent work runs one thing at a time. You hit the limit, type `/clear`, and start over.

Agent teams break through by giving each worker its own clean context window. One session leads. The others work in parallel, each focused on a single piece. Unlike subagents — which can only report back to the parent — teammates talk to *each other*. They share findings, challenge assumptions, coordinate directly.

It's the difference between sending people on separate errands and putting a team in a room.

---

## Setup

```json
// ~/.claude/settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

One env var. Restart Claude Code.

Optional but recommended: install `tmux` so each teammate gets its own visible pane. Without it, everything runs in one terminal — cycle through with Shift+Down.

Requires Claude Code v2.1.32+. Check with `claude --version`.

---

## The Cost Model

Each teammate is a full Claude Code session with its own context window. Tokens scale linearly.

1 agent = 1×. 3 agents ≈ 3–5×.

The best recipe: plan first in plan mode (~10k tokens, cheap). Hand the plan to a team for execution (~100k tokens, focused). Going in blind can burn 500k+ tokens in the wrong direction.

Reserve teams for work that justifies the spend.

---

## The Repo

**[try-it/](try-it/)** — three prompts to copy-paste tonight. Hands on keyboards.

**[go-deeper/](go-deeper/)** — the patterns that separate burning tokens from getting results.

**[field-notes/](field-notes/)** — real projects, real costs, real failures. The stories you'll remember.

---

## When to Use Agent Teams

Is the task complex enough to need more than one session? If no — single session. Fast and cheap.

Can the subtasks run independently in parallel? If no — subagents. Sequential focus.

Do the workers need to coordinate directly with each other? If yes — agent teams. If no — subagents in parallel.

Most work doesn't need a team. When it does, you'll know — you'll be the one typing `/clear` for the third time on the same task.

---

*Vibe Coding Nights · Frontier Makerspace SF*
