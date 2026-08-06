# skill-conflict-detector-demo

**A demo skill library with intentionally colliding descriptions** — see what [skill-conflict-detector](https://github.com/frkentno1-cloud/skill-conflict-detector) does in 2 minutes, without exposing your own skills.

## What's in here

9 skills: 3 deliberately colliding clusters + 2 clean skills.

| Skill | Group | Why |
|---|---|---|
| `daily-report` / `weekly-report` / `monthly-report` | 🔥 Cluster 1 | "write me a report" matches all three |
| `translate-zh-en` / `translate-en-zh` | 🔥 Cluster 2 | "translate this" (no direction given) matches both |
| `meeting-summary` / `meeting-notes` | 🔥 Cluster 3 | "write up the meeting notes" matches both |
| `server-health` | ✅ Clean | no overlap with others |
| `standup-note` | ✅ Clean | no overlap with others |

> Note the last two: they are **similar but not conflicting** (standup vs meeting, health check vs reports). That is the tool's design philosophy — only real user requests that genuinely match multiple skills count as a conflict. Better to miss one than to cry wolf.

## Run it in 2 minutes

```bash
# 1. Install (once)
pip install skill-conflict-detector

# 2. Hard checks — no API key needed, runs instantly
skill-conflict-detector validate --path skills/

# 3. Semantic conflict detection — needs an LLM key (OpenAI-compatible or Anthropic)
export LLM_API_KEY=sk-...
skill-conflict-detector check --path skills/
```

**Expected results**:
- `validate`: passes cleanly (unique names, description quality OK) — hard checks can't see the problem
- `check`: expected to find **2–3 conflict clusters** (report family / translation family / meeting family), writing JSON + HTML reports. Each conflict carries a `fix_type`: `description` (auto-rewrite) / `scope` (needs manual merge, never auto-applied)

Full closed loop (with fix approval and rollback) via `audit`:

```bash
skill-conflict-detector audit --path skills/
```

## Scope

- This library only demonstrates **trigger-description conflicts**. The tool does not check contradictory instruction content or security issues.
- Detection results depend on the LLM you configure; exact output may vary slightly by model — trust the actual `check` output.

## License

Apache-2.0, same as the main project.
