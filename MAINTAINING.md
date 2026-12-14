# Maintaining this plugin

This is the **public** build of the Lucid plugin. The in-app Lucid assistant
runs from a private set of skills, kept in the Lucid monorepo under
`companion/skills-plugin/`. That copy is the upstream: judgement rules, checks
and scripts change there first. Mechanics (parameters, fields, signs, tie-out
fields) live in the connector's tool descriptions and are never repeated here:
a rule that every channel needs goes into the tool description upstream.

## What is different here (keep it on every refresh)

The in-app assistant has machinery that does not exist in a user's own Claude,
so a refresh is **not** a plain copy. These parts are public-only:

| Area | In-app copy | Public copy |
|---|---|---|
| Answer rules (`lucid-platform-guide`) | the assistant's system prompt; figures shown in cards and blocks | a short public-only skill; figures quoted in the answer, derived ones computed with code and labelled |
| Analysis skills | one short skill per statement (P&L, cash, balance sheet, review) | merged into one `lucid-analysis` skill |
| Each skill's `## Answering` section | a short lede beside cards and blocks | quoted figures, 2–3 follow-ups |
| Screens | buttons | menu paths ("Work → Cash accounts") |
| Status, close readiness, how-to | no skill; the tools answer | no skill; `lucid-platform-guide` points to the tools |
| `board-pack` exports | the assistant's own pdf skill | whatever document skills the user has |
| `.mcp.json` | stage/prod per deployment | **prod** endpoint |

## Refresh procedure

1. Diff upstream against this repo: `explain-and-audit` and
   `investigate-data-issue` skill by skill; the upstream statement skills
   (`pl-and-margin-analysis`, `cash-and-runway`, `balance-sheet-review`,
   `financial-position-review`) against the matching rule in `lucid-analysis`.
2. Bring over judgement rules, checks and pitfalls. Do not bring over
   mechanics the tool descriptions already state, or anything about cards,
   blocks or buttons.
3. Copy `scripts/lucid_utils.py` and the skill scripts from upstream, scrub
   them (the scan below), and sync the per-skill copies:
   `for d in skills/*/scripts; do [ -f "$d/lucid_utils.py" ] && cp scripts/lucid_utils.py "$d/"; done`
4. Re-apply the public adaptations to any `## Answering` section that changed.
5. Run the confidentiality scan below, then type check:
   `uvx ty check` (uses `ty.toml`).
6. Bump `version` in `.claude-plugin/plugin.json` **and**
   `.claude-plugin/marketplace.json`.

## Confidentiality scan — must print nothing

This repository is public. No ticket IDs, customer or partner names or codes,
real figures, internal hostnames other than the public MCP endpoint, or
in-app-only mechanics.

```bash
grep -rnE "CU-[a-z0-9]{6,}|present_answer|/mnt/memory|nominat(e|ion)s? .*block|design partner|Companion|xnaw7oe2ga|₪[0-9]" \
  --exclude-dir=.git --exclude=MAINTAINING.md .
```

Use the fictional **Acme Inc. (`ACME`)** with round synthetic figures for
examples. Never use a real company's code, account names or numbers.
