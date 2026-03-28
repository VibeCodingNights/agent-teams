# go deeper

you've run a team. now here's what separates burning tokens from getting results.

---

## plan first, always

the single highest-leverage habit. press Shift+Tab twice to enter plan mode. claude reads your codebase, identifies files, surfaces questions, produces a plan — without touching anything.

```
Plan the refactor of our auth module. I want to split the monolithic 
auth.ts into separate files for JWT handling, session management, 
and middleware. Show me the plan before doing anything.
```

review it. adjust it. *then* hand it to a team:

```
Execute this plan as an agent team. One teammate per module. 
File ownership as outlined in the plan.
```

plan mode costs ~10k tokens. a team that goes in the wrong direction costs 500k+. the plan is a checkpoint before you commit the expensive spend.

this is the pattern every experienced practitioner converges on. explore → plan → execute. the claude code creator uses it daily.

---

## the decomposition problem

this is the hard one. most tasks feel parallelizable until you try.

the canonical example: anthropic's researcher nicholas carlini ran 16 agents building a C compiler. when they hit the linux kernel, they got stuck. compiling the kernel is one giant task. every agent hit the same bug, fixed it, and overwrote each other's changes. 16 agents, zero speedup.

the fix: use GCC as an oracle. compile most of the kernel with GCC, a random subset with claude's compiler. if the kernel broke, the bug was in claude's subset. this turned one monolithic task into many parallel tasks — each agent chasing a different bug in a different file.

**the lesson:** agent teams don't parallelize work for you. you have to find the seams. the question is always: can each agent work on genuinely independent pieces without touching the same files?

good seams:
- frontend / backend / tests — different directories, different concerns
- module A / module B / module C — if they have clean interfaces
- security review / performance review / coverage review — different lenses, same code, read-only

bad seams:
- "refactor this file" split across multiple agents — they'll fight
- sequential dependencies where agent B can't start until agent A finishes
- shared state that multiple agents read and write

when you can't find clean seams, use subagents instead. or run sequential phases: team of 3 does phase 1, clean up, team of 3 does phase 2.

---

## file ownership is law

the single most common failure: two teammates edit the same file.

put it in your CLAUDE.md:

```markdown
## team boundaries

when working in agent teams:
- backend agent: owns src/api/, src/db/, src/middleware/
- frontend agent: owns src/components/, src/hooks/, src/pages/
- test agent: owns src/__tests__/, src/fixtures/
- NO agent touches another agent's directories
```

teammates load your CLAUDE.md automatically. make the boundaries explicit and they'll respect them.

task claiming uses file locking under the hood — but explicit boundaries prevent the ambiguity that creates conflicts in the first place.

---

## you're the lead, not the agent

the team lead (your main claude code session) has a tendency to start implementing instead of delegating. this is the most common complaint from early users.

**delegate mode:** press Shift+Tab on the lead session. in this mode, the lead only coordinates — it won't write code itself. use this when you want the lead to focus purely on task decomposition and synthesis.

**when to intervene:**
- a teammate has been working on the same task for too long — navigate to it directly (Shift+Down → Enter) and ask what's happening
- the lead is doing work instead of delegating — tell it "coordinate only, delegate all implementation"
- a teammate finished early — tell the lead to assign it review work or cleanup

**when to let go:**
- teammates are claiming tasks from the shared list without prompting
- the task list is moving — items going from open → in progress → complete
- teammates are messaging each other directly without routing through the lead

the metaphor from the gas town community is apt: your job is to keep your agents busy and unblocked. you're a manager now. the skills that make someone a strong engineering lead translate directly.

---

## sharp edges (march 2026)

agent teams are experimental. these are the real limitations:

**no session resumption.** if you `/resume` a session, in-progress teammates are gone. the lead may try to message teammates that no longer exist. tell it to spawn new ones.

**task status can lag.** teammates sometimes forget to mark tasks complete, which blocks dependent tasks. if something looks stuck, check whether the work is actually done and update manually.

**shutdown is slow.** teammates finish their current request before shutting down. be patient, or just close the terminal.

**one team per session.** clean up the current team before starting a new one.

**no nested teams.** teammates can't spawn their own teams. keep the hierarchy flat.

**context doesn't carry over.** teammates start fresh with the spawn prompt + your CLAUDE.md. they don't inherit the lead's conversation history. if a teammate seems lost, the lead needs to push more context through the task description.

---

*← [try it](../try-it/) · [field notes →](../field-notes/)*
