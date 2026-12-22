# fe-review-agents

A Claude Code plugin that is also its own marketplace. Two slash commands dispatch six reviewers, then a synthesizer merges their findings. No build step: pushing to `main` is the release.

## Invariants — don't break

- **Dispatch all 6 reviewers in a single assistant message.** No triage, no one-by-one dispatch. The value is per-reviewer context isolation, which holds even if the runtime serializes the calls.
- **Reviewers and synthesizer exchange markdown, not JSON.** One-line findings: `- **[axis/rule-id]** [SEVERITY] Line N: <issue> — <fix>`. Severities are `CRITICAL`, `HIGH`, `MED`, `LOW` only. Don't rename rule IDs without reason: users grep their report history.
- **Only two flags: `lang` and `severity_min`.** `severity_min` goes to the synthesizer only; reviewers always emit all severities. Invalid values fall back to the default with a one-line warning.
- **Reviewers get `tools: Read` only.** In diff mode they analyze the inlined diff without reading files.
- **Conservative is a feature.** A rule must be detectable from the file or diff alone, and a senior frontend reviewer would flag it on a PR. Don't loosen rules to catch more.
- **`diff-review` asks the user to narrow the scope above 2,000 filtered lines.** No automatic chunking.

## Changing things

- Adding a reviewer touches both command files (dispatch row and synthesizer input section): see `docs/adding-a-reviewer.md`. Changing the shipped six also means both READMEs' tables and the architecture diagram.
- `README.md` (Korean, primary) and `README.en.md` are structurally identical. Edit both in the same change.
- `marketplace.json` and `plugin.json` must use the same plugin name, or the install silently fails.
- Quote frontmatter `description` values that contain colons.
- Don't commit strings that look like real provider keys, even fake ones: GitHub push protection blocks them. Use `sk_live_<YOUR_KEY>`.
- Don't bring back pre-0.6.0 vocabulary: "lens" (use "reviewer"), "triage", "JSON merge", "input-mode".
- Commit messages are in Korean with conventional-commit prefixes.
