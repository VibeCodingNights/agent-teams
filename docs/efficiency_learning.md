# Token Efficiency Learnings

## Agent Team Patterns Are Token-Heavy

The `try-it/` prompts (research team, build team, adversarial review) each spawn 3+ agents, and each agent gets its own context window.

For a single "research team" run:

- **Lead agent**: orchestrating + synthesizing = lots of back-and-forth
- **3 teammates**: each doing independent research/reasoning
- **Cross-challenge step**: agents reading each other's output and responding

A single run of one pattern can easily consume **50k–200k+ tokens** depending on depth.

## Cost by Runtime

| Runtime | Cost | Notes |
|---------|------|-------|
| **Claude Code on Max plan** | Rate-limited, no dollar cost | Designed for these patterns. Hit daily rate limits rather than bills. |
| **Anthropic API / SDK** | $5–15+ per team run at Opus rates | Multiplies fast with council/debate patterns (3+ LLM calls per step). |
| **Ollama (Qwen, Llama)** | Free (runs locally) | Good for testing loop mechanics. Weaker at cross-agent coordination and synthesis. |
| **Gemini Flash** | Cheap | Decent quality for prototyping, not frontier-level reasoning. |

## Practical Strategy

- **Use Claude Code on Max** for running the `try-it/` patterns as-is — that's what they're designed for.
- **Use Ollama/Qwen locally** when building your own agent loop from scratch, where you're iterating on architecture (observe/reason/act/evaluate plumbing), not output quality.
- **Build and debug on cheap models, swap in Claude for production.** Validate the structure on free/cheap models, then use Sonnet or Opus when reasoning quality matters.
