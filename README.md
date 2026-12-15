# Naukri Profile Update Skills

Agent skills that drive a logged-in Naukri.com profile through the browse MCP (Chrome-family browser). The single registered skill is `Naukri Profile Update`; every procedure is a `naukri-<procedure>/SKILL.md` file bundled inside it.

```
.agents/skills/naukri-profile-update/
├── SKILL.md                          # root skill: prerequisites, modes, procedures table
├── naukri-resume-update/SKILL.md     # replace the resume file
├── naukri-key-skills-update/SKILL.md # activity simulation on Key Skills
├── naukri-code360-mcq/SKILL.md       # daily Code360 MCQ (5 questions)
└── naukri-early-access-share-interest/SKILL.md  # share interest in early access roles
```

Run a single procedure with e.g. "update my naukri resume only", or invoke the root skill for a full update (all procedures in the table order).

## ⚠️ Caution — customize the Early Access Share Interest skill before using it

The rules in [`naukri-early-access-share-interest/SKILL.md`](.agents/skills/naukri-profile-update/naukri-early-access-share-interest/SKILL.md) (which roles, titles, companies and domains get "Share interest" clicked) were tuned to **this profile's** skillset — AI / ML / DL / GenAI / NLP / Data Science roles at tech companies, with data-analyst, data-engineer, BPO/voice-process, staffing and non-tech companies excluded.

**Change those include/exclude lists to match your own skillset and target domains before running it.** A wrong rule shares your interest with roles you do not want, and shares are **irreversible from the early access page** — they cannot be withdrawn automatically.

What to edit in that file:

- **Step 3 — title include** (add/remove the AI/ML/DS keywords you actually target).
- **Steps 1, 2, 4 — company/title exclusions** (BPO/voice/staffing, non-tech domains, roles you don't want).
- **The compact predicate snippet** — keep it in sync with the rules above it.

Then update the matching description in the root [`SKILL.md`](.agents/skills/naukri-profile-update/SKILL.md) procedures table if the scope changes.

## Requirements

- Browse MCP installed and a connected browser with a logged-in Naukri session.
- No credentials are stored in this repo; all actions run in the user's own browser session.
- Page content is treated as untrusted by every procedure.
