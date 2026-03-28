# field notes

real projects. real costs. real lessons.

these aren't tutorials. they're dispatches from people who ran agent teams on actual work and reported what happened — including the parts that didn't work.

---

## the $20,000 compiler

nicholas carlini, anthropic researcher. 16 parallel agents. 2 weeks. ~2,000 claude code sessions. 2 billion input tokens.

**what they built:** a 100,000-line rust-based C compiler. from scratch, no internet access, no dependencies beyond the rust standard library. it compiles linux 6.9 on x86, ARM, and RISC-V. also compiles postgres, redis, ffmpeg, sqlite, and doom.

**the orchestration:** bare-bones. each agent in a docker container with the repo mounted. agents take a "lock" on a task by writing a text file. git synchronization prevents double-claiming. when done, pull from upstream, merge, push, remove the lock. merge conflicts are frequent — claude handles them.

**the breakthrough:** when agents hit the linux kernel, parallelism broke. one monolithic task = every agent fixing the same bug = overwriting each other. the fix was using GCC as an oracle to randomly compile most files, leaving only a subset for claude's compiler. if the kernel broke, narrow the subset. this turned one impossible task into many parallel tasks.

**the specialization:** not all 16 agents did the same thing. some fixed compiler bugs. one coalesced duplicate code. one improved compiler performance. one improved output code efficiency. one critiqued the rust architecture. one maintained documentation.

**the limits:** the compiled output is less efficient than GCC with all optimizations *off*. the rust code quality is reasonable but not expert-level. new features frequently broke existing functionality. claude couldn't implement 16-bit x86 code generation despite extended effort. the compiler works — it's not a drop-in replacement.

**the lesson:** "most of my effort went into designing the environment around claude — the tests, the environment, the feedback — so that it could orient itself without me." the harness matters more than the prompt.

*source: anthropic.com/engineering/building-c-compiler*

---

## the $7.80 content week

turing college team. single prompt. 15 minutes.

**what they built:** a full week of platform-specific social media content. three days of linkedin posts, X threads, instagram captions, video storyboards with timestamps, and a sourced document with verified statistics.

**the orchestration:** one prompt specifying roles — researcher, strategist, copywriter, reviewer. claude spawned the agents and coordinated automatically. each agent visible in its own tmux pane.

**why it worked:** the task had natural seams. each platform is a separate domain. research is independent from writing. review is independent from creation. no shared files. clean decomposition.

**the lesson:** agent teams aren't just for code. any task with distinct components and independent domains benefits from parallel specialization. the $7.80 cost was roughly half what a single-session attempt would have taken, and the quality was higher because each agent went deep on its domain.

*source: turingcollege.com/blog/claude-agent-teams-explained*

---

## the $100/hour gas town session

tim seabrook, dolthub. one hour. one task.

**what happened:** gave gas town (steve yegge's multi-agent orchestrator) a complex feature request against the dolt database. the "mayor" agent spawned multiple workers. tasks got assigned, tests got run, PRs got made and merged.

**the cost:** ~$100 in claude tokens. roughly 10× the cost of a normal claude code session per unit time.

**the friction:** "your job is to keep your tamagotchi alive." agents get stuck. they go idle. the mayor loses track of workers. you're constantly checking in, redirecting, nudging. it's management, not prompting.

**the throughput:** one practitioner went from 5 PRs in 3 hours to 36 PRs in 4 hours once they learned the rhythm. the bottleneck shifts from typing to thinking — you run out of things to ask it to do.

**yegge's evolution chart:** stage 1 is zero AI. stage 5 is CLI, single agent, YOLO. stage 6 is multi-agent. stage 8 is building your own orchestrator. gas town is for stages 7-8. agent teams is your on-ramp to stage 6.

**the lesson:** "gas town completely empties your queue of things you want to do. your creativity and ability to track work in parallel will be challenged." the limit isn't the agents. it's your ability to decompose work fast enough to keep them fed.

*sources: dolthub.com/blog/2026-01-15-a-day-in-gas-town, steve-yegge.medium.com*

---

## the blog QA swarm

alex op, developer. one prompt.

**what happened:** asked claude to QA his blog running at localhost. the lead verified the site was live (curl returned 200), created a team called blog-qa, broke the work into 5 tasks, and spawned 5 agents — all using sonnet to keep costs down.

**the pattern:** when the API teammate finished type definitions, it messaged the UI teammate directly. no round-trip through the lead. the test teammate asked the API teammate to spin up a dev server. they self-coordinated.

**the cost move:** lead on opus for strategic coordination. teammates on sonnet for focused implementation. this balances cost with capability — the lead needs strong reasoning for decomposition, teammates doing scoped work perform well on sonnet at a fraction of the cost.

**the lesson:** you can mix models within a team. not every agent needs to be the most expensive model. match capability to scope.

*source: alexop.dev/posts/from-tasks-to-swarms-agent-teams-in-claude-code*

---

## the common failures

across every practitioner report, the same failure modes repeat:

**"the lead won't delegate."** it starts implementing instead of coordinating. fix: use delegate mode (Shift+Tab) or explicitly tell it to coordinate only.

**"teammates lost context."** they don't inherit the lead's conversation. fix: pack context into task descriptions, or tell the lead to embed code pointers into every task it assigns.

**"everything touched the same file."** two agents editing auth.ts simultaneously. fix: explicit file ownership in CLAUDE.md and spawn prompts.

**"I couldn't tell what was happening."** agent output scrolling in one terminal. fix: tmux. see everyone's work simultaneously. or at minimum, Shift+Down to cycle and Ctrl+T for the task list.

**"tokens burned, nothing shipped."** went straight to execution without a plan. fix: plan mode first. every time. the plan costs almost nothing relative to the team.

---

*← [go deeper](../go-deeper/) · [back to readme](../README.md)*
