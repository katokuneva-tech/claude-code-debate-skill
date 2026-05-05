# /debate — Dialectical Analyzer for Claude Code

Multi-agent adversarial debate skill for Claude Code. Performs deep critical analysis of documents, claims, and threads through structured debates with independent verification.

## How it works

The skill runs a 7-phase pipeline:

1. **Input & Language Detection** — reads PDFs, URLs, markdown, or plain text claims
2. **Segmentation** — identifies 3-7 key claims/themes for analysis
3. **Steelmanning** — strengthens each claim to its best version before critique
4. **Adversarial Debate** — Advocate vs Skeptic in isolated agent contexts (2-7 rounds with dynamic stopping)
5. **Chain of Verification** — independent factored verification of debate conclusions
6. **Hegelian Synthesis** — thesis + antithesis → integrated understanding
7. **Report** — narrative-style analytical essay saved as markdown

Each debate participant (Advocate, Skeptic) runs as a separate Agent subagent with isolated context, ensuring genuine separation of perspectives.

## When to use

- Analyzing research reports, market studies, strategy documents
- Critically evaluating claims and trends
- Finding biases and blind spots in reasoning
- Getting a balanced view when simple summarization loses nuance

## Installation

Copy the skill directory to your Claude Code skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r . ~/.claude/skills/debate
```

Then restart Claude Code. The `/debate` command will be available.

## Usage examples

```
/debate path/to/report.pdf
/debate path/to/report.pdf --focus "Is the market sizing realistic?"
/debate "AI agents will replace 50% of knowledge workers by 2027"
/debate https://example.com/article
```

## Output

The skill produces a markdown file (`*_debate_analysis.md`) in your working directory with:

- Executive Summary (2-3 paragraphs)
- Per-segment analysis with verdicts (STRONG / MODERATE / WEAK / CONTESTED)
- Full debate transcripts in collapsible sections
- Cross-segment synthesis
- Actionable recommendations grouped by confidence level

## Language

The analysis language is auto-detected from input. All output matches the input language.

## License

MIT
