# try it

three prompts. copy-paste. watch what happens.

start with whichever fits what you brought tonight. each one takes 10–20 minutes and costs a few dollars in tokens.

---

## 1. research team

three agents investigate a problem from different angles, then challenge each other.

```
I'm designing [your idea here]. Create an agent team to explore this 
from three angles:

- one teammate focused on UX and developer experience
- one on technical architecture and tradeoffs
- one playing devil's advocate — poking holes in everything

Have them share findings and challenge each other before synthesizing.
```

**what to watch for:**
- the moment a teammate messages another directly — not through the lead
- the devil's advocate actually pushing back, not just agreeing
- how the lead synthesizes three conflicting perspectives

**why this one first:** research is forgiving. if a teammate goes down an unproductive path, you've lost some tokens but no code is affected. low stakes, high signal.

---

## 2. build team

three agents each own a layer. no overlapping files.

```
Create an agent team to build [your feature].

- teammate "backend": owns src/api/ — implements the endpoints
- teammate "frontend": owns src/components/ — builds the UI
- teammate "tests": owns src/tests/ — writes tests against both layers

They should coordinate on the API contract. Frontend and tests should 
wait for backend to define the interface before building against it.
```

**what to watch for:**
- file ownership actually holding — no two teammates editing the same file
- the moment frontend asks backend a question directly
- whether the lead starts implementing instead of delegating (redirect it if so: "delegate this to your teammates")
- how the task list tracks dependencies — blocked tasks unblocking automatically

**the key move:** be specific about who owns which directories. vague ownership = merge conflicts.

---

## 3. adversarial review

three agents review existing code, each through a different lens.

```
Create an agent team to review [file, PR, or module]. 
Spawn three reviewers:

- one focused on security vulnerabilities
- one checking performance bottlenecks  
- one validating test coverage and edge cases

Each reviewer should challenge the others' findings.
Coordinate into a single report.
```

**what to watch for:**
- a single reviewer gravitates toward one type of issue. three specialists go deep on three domains simultaneously
- findings that one reviewer catches that the others missed entirely
- whether they actually challenge each other or just produce independent reports

---

## controls while it's running

| shortcut | what it does |
|----------|-------------|
| Shift+Down | cycle between teammates |
| Ctrl+T | view the shared task list |
| Enter | talk directly to the selected teammate |
| Escape | interrupt a teammate |

you're not locked to the lead. navigate to any teammate, give extra instructions, ask questions, redirect. it's the same as opening another claude code instance — you just go down, hit enter, and you're talking to that agent directly.

---

## if things go sideways

**teammate stuck on a task:** tell the lead to check in, or navigate to the teammate directly and nudge it.

**lead implementing instead of delegating:** tell it "you are the coordinator. delegate this to your teammates." or use delegate mode (Shift+Tab on the lead).

**teammate lost context:** teammates don't inherit the lead's conversation history. if a teammate seems confused, the lead needs to send it more context through the task description or a direct message.

**too many tmux panes:** start with 3 teammates. anything more than 4 gets cluttered fast. if you need more work done, run sequential phases with small teams rather than one massive team.

---

*← [back to readme](../README.md) · [go deeper →](../go-deeper/)*
