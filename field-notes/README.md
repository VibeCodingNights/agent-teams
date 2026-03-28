# Field Notes

Real projects. Real costs. Real lessons.

These aren't tutorials. They're dispatches from people who ran agent teams on actual work and reported what happened — including the parts that didn't work.

---

## The $20,000 Compiler

Nicholas Carlini, Anthropic researcher. 16 parallel agents. 2 weeks. ~2,000 Claude Code sessions. 2 billion input tokens.

**What they built:** A 100,000-line Rust-based C compiler. From scratch, no internet access, no dependencies beyond the Rust standard library. It compiles Linux 6.9 on x86, ARM, and RISC-V. Also compiles Postgres, Redis, FFmpeg, SQLite, and Doom.

**The orchestration:** Bare-bones. Each agent in a Docker container with the repo mounted. Agents take a "lock" on a task by writing a text file. Git synchronization prevents double-claiming. When done, pull from upstream, merge, push, remove the lock. Merge conflicts are frequent — Claude handles them.

**The breakthrough:** When agents hit the Linux kernel, parallelism broke. One monolithic task = every agent fixing the same bug = overwriting each other. The fix was using GCC as an oracle to randomly compile most files, leaving only a subset for Claude's compiler. If the kernel broke, narrow the subset. This turned one impossible task into many parallel tasks.

**The specialization:** Not all 16 agents did the same thing. Some fixed compiler bugs. One coalesced duplicate code. One improved compiler performance. One improved output code efficiency. One critiqued the Rust architecture. One maintained documentation.

**The limits:** The compiled output is less efficient than GCC with all optimizations *off*. The Rust code quality is reasonable but not expert-level. New features frequently broke existing functionality. Claude couldn't implement 16-bit x86 code generation despite extended effort. The compiler works — it's not a drop-in replacement.

**The lesson:** "Most of my effort went into designing the environment around Claude — the tests, the environment, the feedback — so that it could orient itself without me." The harness matters more than the prompt.

*Source: anthropic.com/engineering/building-c-compiler*

---

## The $7.80 Content Week

Turing College team. Single prompt. 15 minutes.

**What they built:** A full week of platform-specific social media content. Three days of LinkedIn posts, X threads, Instagram captions, video storyboards with timestamps, and a sourced document with verified statistics.

**The orchestration:** One prompt specifying roles — researcher, strategist, copywriter, reviewer. Claude spawned the agents and coordinated automatically. Each agent visible in its own tmux pane.

**Why it worked:** The task had natural seams. Each platform is a separate domain. Research is independent from writing. Review is independent from creation. No shared files. Clean decomposition.

**The lesson:** Agent teams aren't just for code. Any task with distinct components and independent domains benefits from parallel specialization. The $7.80 cost was roughly half what a single-session attempt would have taken, and the quality was higher because each agent went deep on its domain.

*Source: turingcollege.com/blog/claude-agent-teams-explained*

---

## The $100/Hour Gas Town Session

Tim Seabrook, DoltHub. One hour. One task.

**What happened:** Gave Gas Town (Steve Yegge's multi-agent orchestrator) a complex feature request against the Dolt database. The "mayor" agent spawned multiple workers. Tasks got assigned, tests got run, PRs got made and merged.

**The cost:** ~$100 in Claude tokens. Roughly 10× the cost of a normal Claude Code session per unit time.

**The friction:** "Your job is to keep your tamagotchi alive." Agents get stuck. They go idle. The mayor loses track of workers. You're constantly checking in, redirecting, nudging. It's management, not prompting.

**The throughput:** One practitioner went from 5 PRs in 3 hours to 36 PRs in 4 hours once they learned the rhythm. The bottleneck shifts from typing to thinking — you run out of things to ask it to do.

**Yegge's evolution chart:** Stage 1 is zero AI. Stage 5 is CLI, single agent, YOLO. Stage 6 is multi-agent. Stage 8 is building your own orchestrator. Gas Town is for stages 7-8. Agent teams is your on-ramp to stage 6.

**The lesson:** "Gas Town completely empties your queue of things you want to do. Your creativity and ability to track work in parallel will be challenged." The limit isn't the agents. It's your ability to decompose work fast enough to keep them fed.

*Sources: dolthub.com/blog/2026-01-15-a-day-in-gas-town, steve-yegge.medium.com*

---

## The Blog QA Swarm

Alex Op, developer. One prompt.

**What happened:** Asked Claude to QA his blog running at localhost. The lead verified the site was live (curl returned 200), created a team called blog-qa, broke the work into 5 tasks, and spawned 5 agents — all using Sonnet to keep costs down.

**The pattern:** When the API teammate finished type definitions, it messaged the UI teammate directly. No round-trip through the lead. The test teammate asked the API teammate to spin up a dev server. They self-coordinated.

**The cost move:** Lead on Opus for strategic coordination. Teammates on Sonnet for focused implementation. This balances cost with capability — the lead needs strong reasoning for decomposition, teammates doing scoped work perform well on Sonnet at a fraction of the cost.

**The lesson:** You can mix models within a team. Not every agent needs to be the most expensive model. Match capability to scope.

*Source: alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code*

---

## The Common Failures

Across every practitioner report, the same failure modes repeat:

**"The lead won't delegate."** It starts implementing instead of coordinating. Fix: use delegate mode (Shift+Tab) or explicitly tell it to coordinate only.

**"Teammates lost context."** They don't inherit the lead's conversation. Fix: pack context into task descriptions, or tell the lead to embed code pointers into every task it assigns.

**"Everything touched the same file."** Two agents editing auth.ts simultaneously. Fix: explicit file ownership in CLAUDE.md and spawn prompts.

**"I couldn't tell what was happening."** Agent output scrolling in one terminal. Fix: tmux. See everyone's work simultaneously. Or at minimum, Shift+Down to cycle and Ctrl+T for the task list.

**"Tokens burned, nothing shipped."** Went straight to execution without a plan. Fix: plan mode first. Every time. The plan costs almost nothing relative to the team.

---

*← [Go Deeper](../go-deeper/) · [Back to Readme](../README.md)*
