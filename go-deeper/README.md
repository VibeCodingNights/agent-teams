# Go Deeper

You've run a team. Now here's what separates burning tokens from getting results.

---

## Plan First, Always

The single highest-leverage habit. Press Shift+Tab twice to enter plan mode. Claude reads your codebase, identifies files, surfaces questions, produces a plan — without touching anything.

```
Plan the refactor of our auth module. I want to split the monolithic
auth.ts into separate files for JWT handling, session management,
and middleware. Show me the plan before doing anything.
```

Review it. Adjust it. *Then* hand it to a team:

```
Execute this plan as an agent team. One teammate per module.
File ownership as outlined in the plan.
```

Plan mode costs ~10k tokens. A team that goes in the wrong direction costs 500k+. The plan is a checkpoint before you commit the expensive spend.

This is the pattern every experienced practitioner converges on. Explore → plan → execute. The Claude Code creator uses it daily.

---

## The Decomposition Problem

This is the hard one. Most tasks feel parallelizable until you try.

The canonical example: Anthropic's researcher Nicholas Carlini ran 16 agents building a C compiler. When they hit the Linux kernel, they got stuck. Compiling the kernel is one giant task. Every agent hit the same bug, fixed it, and overwrote each other's changes. 16 agents, zero speedup.

The fix: use GCC as an oracle. Compile most of the kernel with GCC, a random subset with Claude's compiler. If the kernel broke, the bug was in Claude's subset. This turned one monolithic task into many parallel tasks — each agent chasing a different bug in a different file.

**The lesson:** Agent teams don't parallelize work for you. You have to find the seams. The question is always: can each agent work on genuinely independent pieces without touching the same files?

Good seams:
- Frontend / backend / tests — different directories, different concerns
- Module A / module B / module C — if they have clean interfaces
- Security review / performance review / coverage review — different lenses, same code, read-only

Bad seams:
- "Refactor this file" split across multiple agents — they'll fight
- Sequential dependencies where agent B can't start until agent A finishes
- Shared state that multiple agents read and write

When you can't find clean seams, use subagents instead. Or run sequential phases: team of 3 does phase 1, clean up, team of 3 does phase 2.

---

## File Ownership Is Law

The single most common failure: two teammates edit the same file.

Put it in your CLAUDE.md:

```markdown
## team boundaries

when working in agent teams:
- backend agent: owns src/api/, src/db/, src/middleware/
- frontend agent: owns src/components/, src/hooks/, src/pages/
- test agent: owns src/__tests__/, src/fixtures/
- NO agent touches another agent's directories
```

Teammates load your CLAUDE.md automatically. Make the boundaries explicit and they'll respect them.

Task claiming uses file locking under the hood — but explicit boundaries prevent the ambiguity that creates conflicts in the first place.

---

## You're the Lead, Not the Agent

The team lead (your main Claude Code session) has a tendency to start implementing instead of delegating. This is the most common complaint from early users.

**Delegate mode:** Press Shift+Tab on the lead session. In this mode, the lead only coordinates — it won't write code itself. Use this when you want the lead to focus purely on task decomposition and synthesis.

**When to intervene:**
- A teammate has been working on the same task for too long — navigate to it directly (Shift+Down → Enter) and ask what's happening
- The lead is doing work instead of delegating — tell it "coordinate only, delegate all implementation"
- A teammate finished early — tell the lead to assign it review work or cleanup

**When to let go:**
- Teammates are claiming tasks from the shared list without prompting
- The task list is moving — items going from open → in progress → complete
- Teammates are messaging each other directly without routing through the lead

The metaphor from the Gas Town community is apt: your job is to keep your agents busy and unblocked. You're a manager now. The skills that make someone a strong engineering lead translate directly.

---

## Sharp Edges (March 2026)

Agent teams are experimental. These are the real limitations:

**No session resumption.** If you `/resume` a session, in-progress teammates are gone. The lead may try to message teammates that no longer exist. Tell it to spawn new ones.

**Task status can lag.** Teammates sometimes forget to mark tasks complete, which blocks dependent tasks. If something looks stuck, check whether the work is actually done and update manually.

**Shutdown is slow.** Teammates finish their current request before shutting down. Be patient, or just close the terminal.

**One team per session.** Clean up the current team before starting a new one.

**No nested teams.** Teammates can't spawn their own teams. Keep the hierarchy flat.

**Context doesn't carry over.** Teammates start fresh with the spawn prompt + your CLAUDE.md. They don't inherit the lead's conversation history. If a teammate seems lost, the lead needs to push more context through the task description.

---

*← [Try It](../try-it/) · [Field Notes →](../field-notes/)*
