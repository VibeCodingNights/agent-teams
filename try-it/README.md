# Try It

Three prompts. Copy-paste. Watch what happens.

Start with whichever fits what you brought tonight. Each one takes 10–20 minutes and costs a few dollars in tokens.

---

## 1. Research Team

Three agents investigate a problem from different angles, then challenge each other.

```
I'm designing [your idea here]. Create an agent team to explore this
from three angles:

- one teammate focused on UX and developer experience
- one on technical architecture and tradeoffs
- one playing devil's advocate — poking holes in everything

Have them share findings and challenge each other before synthesizing.
```

**What to watch for:**
- The moment a teammate messages another directly — not through the lead
- The devil's advocate actually pushing back, not just agreeing
- How the lead synthesizes three conflicting perspectives

**Why this one first:** Research is forgiving. If a teammate goes down an unproductive path, you've lost some tokens but no code is affected. Low stakes, high signal.

---

## 2. Build Team

Three agents each own a layer. No overlapping files.

```
Create an agent team to build [your feature].

- teammate "backend": owns src/api/ — implements the endpoints
- teammate "frontend": owns src/components/ — builds the UI
- teammate "tests": owns src/tests/ — writes tests against both layers

They should coordinate on the API contract. Frontend and tests should
wait for backend to define the interface before building against it.
```

**What to watch for:**
- File ownership actually holding — no two teammates editing the same file
- The moment frontend asks backend a question directly
- Whether the lead starts implementing instead of delegating (redirect it if so: "delegate this to your teammates")
- How the task list tracks dependencies — blocked tasks unblocking automatically

**The key move:** Be specific about who owns which directories. Vague ownership = merge conflicts.

---

## 3. Adversarial Review

Three agents review existing code, each through a different lens.

```
Create an agent team to review [file, PR, or module].
Spawn three reviewers:

- one focused on security vulnerabilities
- one checking performance bottlenecks
- one validating test coverage and edge cases

Each reviewer should challenge the others' findings.
Coordinate into a single report.
```

**What to watch for:**
- A single reviewer gravitates toward one type of issue. Three specialists go deep on three domains simultaneously
- Findings that one reviewer catches that the others missed entirely
- Whether they actually challenge each other or just produce independent reports

---

## Controls While It's Running

| shortcut | what it does |
|----------|-------------|
| Shift+Down | Cycle between teammates |
| Ctrl+T | View the shared task list |
| Enter | Talk directly to the selected teammate |
| Escape | Interrupt a teammate |

You're not locked to the lead. Navigate to any teammate, give extra instructions, ask questions, redirect. It's the same as opening another Claude Code instance — you just go down, hit enter, and you're talking to that agent directly.

---

## If Things Go Sideways

**Teammate stuck on a task:** Tell the lead to check in, or navigate to the teammate directly and nudge it.

**Lead implementing instead of delegating:** Tell it "you are the coordinator. Delegate this to your teammates." Or use delegate mode (Shift+Tab on the lead).

**Teammate lost context:** Teammates don't inherit the lead's conversation history. If a teammate seems confused, the lead needs to send it more context through the task description or a direct message.

**Too many tmux panes:** Start with 3 teammates. Anything more than 4 gets cluttered fast. If you need more work done, run sequential phases with small teams rather than one massive team.

---

*← [Back to Readme](../README.md) · [Go Deeper →](../go-deeper/)*
