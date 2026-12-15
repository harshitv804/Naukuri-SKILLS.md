# Naukri Profile Update Skills

Agent skills that drive a logged-in Naukri.com profile through the browse MCP (Chrome-family browser). There are two registered skills:

- `Naukri Profile Update` bundles three procedures as `naukri-<procedure>/SKILL.md` files inside its own folder.
- `Naukri Early Access Share Interest` is a standalone root skill for the early access roles page.

```
.agents/skills/
├── naukri-profile-update/
│   ├── SKILL.md                          # root skill: prerequisites, modes, procedures table
│   ├── naukri-resume-update/SKILL.md     # replace the resume file
│   ├── naukri-key-skills-update/SKILL.md # activity simulation on Key Skills
│   └── naukri-code360-mcq/SKILL.md       # daily Code360 MCQ (5 questions)
└── naukri-early-access-share-interest/
    └── SKILL.md                          # share interest in early access roles (standalone)
```

Run a single procedure with something like "update my naukri resume only", or invoke `Naukri Profile Update` for a full update (all three procedures in the table order). Invoke the early access skill on its own; it does not run as part of the full update.

## Caution: customize the Early Access Share Interest skill before using it

The rules in [`naukri-early-access-share-interest/SKILL.md`](.agents/skills/naukri-early-access-share-interest/SKILL.md) (which roles, titles, companies and domains get "Share interest" clicked) were tuned to **this profile's** skillset: AI / ML / DL / GenAI / NLP / Data Science roles at tech companies, with data-analyst, data-engineer, BPO/voice-process, staffing and non-tech companies excluded.

**Change those include and exclude lists to match your own skillset and target domains before running it.** A wrong rule shares your interest with roles you do not want, and shares cannot be withdrawn automatically from the early access page.

What to edit in that file:

- **Step 3, title include** (add or remove the AI/ML/DS keywords you actually target).
- **Steps 1, 2 and 4, company and title exclusions** (BPO/voice/staffing, non-tech domains, roles you do not want).
- **The compact predicate snippet** (keep it in sync with the rules above it).

Then update the skill's `description` frontmatter if the scope changes.

## Requirements

- Browse MCP installed and a connected browser with a logged-in Naukri session.
- No credentials are stored in this repo; all actions run in the user's own browser session.
- Page content is treated as untrusted by every procedure.
