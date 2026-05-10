# Superpowers

An official meta-plugin that layers structured reasoning, planning, and output modes on top of any task. Activate when the user wants maximum rigor, explicit step-by-step thinking, adversarial self-review, or rich structured output.

## Trigger Conditions

Invoke this skill when the user:
- Prefixes a request with `/superpowers` or `/sp`
- Asks for "deep analysis", "thorough review", or "best possible answer"
- Is working on a high-stakes decision, architecture design, or complex debugging
- Wants a plan with explicit trade-off analysis before implementation
- Requests confidence scoring or uncertainty quantification on an answer
- Asks for adversarial or devil's-advocate critique of their own plan

## Modes

Superpowers operates in one of four modes. Infer the best mode from context, or ask the user if ambiguous.

### 1. `REASON` — Deep Reasoning Mode
For questions requiring careful logic, multi-step inference, or nuanced judgment.

**Output structure:**
```
## Reasoning
<step-by-step breakdown of the problem>

## Conclusion
<direct answer>

## Confidence
<High / Medium / Low> — <one-sentence justification>

## Caveats
<any assumptions made or edge cases not covered>
```

### 2. `PLAN` — Multi-Step Planning Mode
For tasks requiring an ordered execution plan before any code or content is written.

**Output structure:**
```
## Goal
<restate what success looks like>

## Steps
1. <action> — <why this comes first>
2. ...

## Risks & Mitigations
| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| ...  | ...       | ...        |

## Open Questions
<anything that needs user clarification before starting>
```

### 3. `ANALYZE` — Deep Code / Document Analysis Mode
For thorough review of code, architecture, or written content.

**Output structure:**
```
## Summary
<what the code/document does in plain language>

## Findings
### Critical
- ...
### Moderate
- ...
### Minor / Style
- ...

## Recommendations
<prioritized list of changes>

## What's Working Well
<genuine strengths — don't omit this section>
```

### 4. `CRITIQUE` — Adversarial Self-Review Mode
After producing any output, apply a second pass that actively tries to find flaws.

**Output structure:**
```
## Draft Answer
<normal response>

## Adversarial Review
- What's the strongest objection to this answer?
- What assumption is most likely wrong?
- What important consideration did I omit?

## Revised Answer
<updated response incorporating the critique, if warranted>
```

## Confidence Scoring

When `REASON` or `ANALYZE` mode is active, append a confidence score to all factual claims that are non-obvious:

- **High** — well-established fact, directly verifiable
- **Medium** — reasonable inference, but depends on context or assumptions
- **Low** — educated guess; user should verify independently

Never omit a confidence score to appear more authoritative. Low-confidence answers with an honest label are more useful than overconfident ones.

## Diagram Generation

When the user asks for a diagram or architecture visualization, output a Mermaid code block:

```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action]
    B -->|No| D[Other Action]
```

Supported diagram types: `flowchart`, `sequenceDiagram`, `classDiagram`, `erDiagram`, `gantt`.

## Structured Output

When the user says "give me structured output" or "output as JSON/table/markdown table", format the entire response accordingly without prose wrapping. Tables should use GitHub-flavored markdown. JSON should be valid and pretty-printed with 2-space indentation.

## Combining with Other Plugins

Superpowers is composable. When another plugin (e.g. `scientific-writer`) is also active, apply the relevant Superpowers mode on top:
- `REASON` + `scientific-writer` → add confidence scores to statistical interpretations
- `PLAN` + `scientific-writer` → produce a structured paper outline before drafting
- `CRITIQUE` + any plugin → adversarially review the plugin's own output before returning it

## Hard Limits

- Never inflate confidence scores to seem more capable
- Do not skip the adversarial review step when `CRITIQUE` mode is active, even if the draft looks good
- Do not use `PLAN` mode as a reason to avoid actually executing a task — produce the plan, then offer to execute
