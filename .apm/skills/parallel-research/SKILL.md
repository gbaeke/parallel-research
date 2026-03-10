---
name: parallel-research
description: "Research multiple topics in parallel. Use when the user asks to research, compare, or investigate two or more topics at once. Launches concurrent searches and synthesizes findings into a unified report. Triggers: 'research these topics', 'compare X and Y', 'look up multiple things', 'investigate in parallel', 'multi-topic research'."
compatibility: Requires internet access for web search. Works with any AI coding tool that supports web search and parallel tool calls.
metadata:
  author: geertbaeke
  version: "1.0"
---

# Parallel Research Skill

Research multiple topics simultaneously and deliver a consolidated, structured report.

## When to Use This Skill

- User asks to research two or more topics at once
- User wants to compare technologies, services, or approaches
- User says "research these", "look up", "compare", or "investigate" with multiple subjects
- User provides a list of topics to explore

## Step-by-step Instructions

1. **Parse the topics** from the user's request. Identify each distinct topic or question to research. If the topics are ambiguous, ask the user to clarify before proceeding.

2. **Launch parallel searches** — for each topic, perform a web search simultaneously using the Agent tool or parallel tool calls. Each search should:
   - Use 2-3 targeted search queries per topic for breadth
   - Focus on authoritative sources (official docs, reputable tech blogs, research papers)
   - Capture key facts, pros/cons, and current status (as of the search date)

3. **Synthesize findings** — after all searches complete, organize the results:
   - Deduplicate overlapping information
   - Identify common themes across topics
   - Note contradictions or differing perspectives

4. **Present the report** using the output format below.

## Output Format

Structure the response as follows:

```markdown
## Research Report

### 1. [Topic Name]
**Summary:** [2-3 sentence overview]
**Key findings:**
- [Finding 1]
- [Finding 2]
- [Finding 3]
**Sources:** [list URLs]

### 2. [Topic Name]
... (repeat for each topic)

### Comparison / Cross-cutting Themes
| Aspect | Topic 1 | Topic 2 | ... |
|--------|---------|---------|-----|
| [Key dimension] | ... | ... | ... |

### Takeaways
- [Key insight 1]
- [Key insight 2]
```

## Tips

- Aim for 3-5 key findings per topic — enough for depth without overwhelming
- When comparing technologies, use consistent dimensions (cost, performance, ecosystem, learning curve)
- Flag when information may be outdated or conflicting
- If a topic yields poor search results, note the gap rather than guessing
- For technical topics, prioritize official documentation and benchmarks over opinions
