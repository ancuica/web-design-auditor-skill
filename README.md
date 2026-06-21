# web-design-auditor-skill

> [!NOTE]
> This skill is now part of a combined project — the full **analyze → template → audit** loop lives at **[ancuica/web-design-pipeline](https://github.com/ancuica/web-design-pipeline)** (see `skills/web-design-auditor`). This standalone repo remains available, but new work happens in the combined project.

An [agent skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview) that audits how faithfully a **built website** embodies the **design system** described in a website-analysis note. It grades palette, typography, layout grammars, voice, naming, accessibility — and especially whether the site's defining **"one move"** survived — then returns a scored report and a prioritized punch list.

It's the verification step that closes the loop:

```
analyze (reference → analysis) → create (analysis → template) → build (template → site) → AUDIT (site vs analysis) ↺
```

Companion skills: [web-template-creation-skill](https://github.com/ancuica/web-template-creation-skill).

## What it does

Given the **analysis** (the contract) and the **build** (a directory of HTML, a dev server, or a live URL), it:

- Extracts the intended design contract from the analysis, including the *keep-vs-fix posture*.
- Observes the build with cited evidence (hex values, `file:line`, rendered copy).
- Scores each dimension 0–5 and labels it `MATCH` / `DRIFT` / `MISSING` / `REGRESSION` / `POSTURE`.
- Judges the **one move** explicitly (weighted ×2) and leads with it if compromised.
- Emits a punch list ordered by severity, plus a list of intentional quirks it correctly left alone.

It **reports only** — it does not edit the site. Hand its punch list to a template/build step to act on.

## Files

| File | Purpose |
| ---- | ------- |
| [`SKILL.md`](./SKILL.md) | The skill: frontmatter + inputs, procedure, scoring rubric, report format, rules. |
| [`reference.md`](./reference.md) | A worked audit contract and a filled example scorecard. |

## Install

```shell
git clone https://github.com/ancuica/web-design-auditor-skill.git
cp -r web-design-auditor-skill ~/.pi/agent/skills/web-design-auditor
# then restart your agent or run /reload
```

(Path varies by agent — adjust to wherever your tool loads skills.)

## Use

1. Provide the original website-analysis note **and** the build to audit (files, server, or URL).
2. Invoke the skill; read the scorecard + punch list.
3. Feed the punch list back into your template/build step and re-audit.

## Design notes

- **Evidence over opinion** — every verdict cites a value, location, or string.
- **Honors posture** — intentional quirks flagged in the analysis are not treated as bugs.
- **Markup-level** — without a browser it audits CSS values, copy, and structure, and says so rather than claiming pixel certainty.

## License

[MIT](./LICENSE).
