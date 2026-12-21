# CRE marketing skills

Nine agent skills. Eight are for people who market and lease commercial space. Each skill is a folder with a `SKILL.md` that teaches an AI agent one job: a leasing flyer, a broker email, a listing page audit, a lease-up plan, turning a finished scoping project into agent-ready tickets, and so on. They work in Claude Code, Cursor, Codex and other tools that read the Agent Skills format.

They come from Filling Spaces, a newsletter about commercial real estate leasing and marketing by Eric Golman. Subscribe at https://readfillingspaces.com/subscribe.

The skills are plain instructions, checklists and fictional examples. They do not call any service and they do not need an account.

## What you get

Each skill has the same parts: the inputs to collect first, a step-by-step workflow, a checklist, a fictional example, and a list of pitfalls. Where a real campaign is cited, it is credited, linked and labeled as reported by the source.

## Skill index

| Skill | What it does |
|---|---|
| [`cre-leasing-flyer-and-om-section`](skills/cre-leasing-flyer-and-om-section/SKILL.md) | Writes a leasing flyer, availability sheet or the marketing section of an OM, built around one advantage, a plain-text spec block and a named next step. |
| [`cre-listing-page-audit`](skills/cre-listing-page-audit/SKILL.md) | Audits one property or suite web page for cost, specs, availability, contact path and findability, and returns a prioritized fix list with no scores. |
| [`cre-broker-email-blast`](skills/cre-broker-email-blast/SKILL.md) | Plans and writes broker emails, as a single blast or a five-email series, with one job per email and the commission stated up front. |
| [`cre-lease-up-launch-plan`](skills/cre-lease-up-launch-plan/SKILL.md) | Builds a lease-up plan with checklists for pre-launch, pre-leasing, grand opening and post-opening, with a separate offer for each moment. |
| [`cre-listing-linkedin-post`](skills/cre-listing-linkedin-post/SKILL.md) | Writes a short LinkedIn post for an availability, a signed tenant, an opening or a marketing result, in a plain operator voice. |
| [`cre-tour-follow-up-sequence`](skills/cre-tour-follow-up-sequence/SKILL.md) | Writes the first inquiry reply, tour confirmation, post-tour follow-up, one no-reply nudge, a win-back and a phone script. |
| [`cre-signage-and-drive-by`](skills/cre-signage-and-drive-by/SKILL.md) | Briefs for-lease signs, pylons, construction fences, window vinyl and text-keyword signs, with a vendor brief template. |
| [`cre-tenant-ad-copy`](skills/cre-tenant-ad-copy/SKILL.md) | Writes Meta and LinkedIn ad copy aimed at tenants, with angles for each lease-up moment and a testing plan. |
| [`scoping-to-implementation`](skills/scoping-to-implementation/SKILL.md) | Cap off a scoping project: map all work, settle conflicts, and turn every ticket into an agent-ready, sandbox-first draft before implementation starts. |

## Install

Each skill is self-contained. Copy the folders you want from `skills/` into the skills folder your tool reads. The folder name must match the `name` in the `SKILL.md` file, so do not rename them.

Clone the repo first:

```
git clone https://github.com/eric-golman/cre-marketing-skills.git
```

### Claude Code

For every project on your machine:

```
mkdir -p ~/.claude/skills
cp -r cre-marketing-skills/skills/* ~/.claude/skills/
```

For one project, copy into `.claude/skills/` at the project root and commit it.

### Cursor

```
mkdir -p ~/.cursor/skills
cp -r cre-marketing-skills/skills/* ~/.cursor/skills/
```

For one project, use `.cursor/skills/` or `.agents/skills/` at the project root. Cursor also reads `.claude/skills/`, so a copy you made for Claude Code works there too.

### Codex

```
mkdir -p ~/.agents/skills
cp -r cre-marketing-skills/skills/* ~/.agents/skills/
```

For one repository, use `.agents/skills/` at the repository root.

### Claude.ai and other apps that take an upload

Zip one skill folder so that the folder is at the top of the zip, then upload it in the app's skills settings.

```
cd cre-marketing-skills/skills
zip -r cre-broker-email-blast.zip cre-broker-email-blast
```

### Other tools

If your tool reads `SKILL.md` files, copy the folders to the location its documentation names. If it does not support skills, open a `SKILL.md` and paste its body into your tool's custom instructions or a prompt. The frontmatter is the only part that is specific to the skill format.

Tool folders change. If a path above does not work, check your tool's current documentation.

## How to use them

Ask in plain words and name the property. Examples:

- "Write the marketing section of the OM for Suite 140, using the fact sheet I pasted."
- "Audit this listing page and give me a fix list: [URL]."
- "Plan the lease-up for a 100,000 SF multi-tenant industrial park opening in April."
- "Draft five broker emails for The Alder Building."

The agent will ask for facts it does not have. Give it real numbers. The skills tell the agent not to invent rates, specs, availability or results, and to mark gaps instead.

## Rules every skill follows

- Never invent a number. Missing facts become `[TBD]` placeholders or questions.
- Show the rate with its basis, and an estimated all-in monthly cost when the inputs exist.
- Put the facts on the page as text, not only in a PDF or an image.
- Give each lease-up moment its own offer, not one "book a tour" for everything.
- Use true unit counts. Tenants and brokers talk.
- Label reported results as reported by their source, with the source's caveats.
- Examples use fictional properties and made-up numbers, and say so.

## About the examples

Property names such as Larkfield Commerce Center, The Alder Building and Cedar Row are fictional. So are the people, phone numbers (555 numbers), rates and results in them. Real campaigns are cited only where noted, with credit, a source link, and the source's own results labeled as reported. No private deal data is in this repo.

## Credit

By Eric Golman, for Filling Spaces. Filling Spaces is a newsletter for CRE marketers because no one went to school for this stuff.

Subscribe: https://readfillingspaces.com/subscribe

If you use these skills in a published template, course or product, please credit Filling Spaces and link to readfillingspaces.com.

## License

MIT. See [`LICENSE`](LICENSE). Copyright (c) 2026 eric-golman.

MIT lets anyone use, copy, change and share these skills, including commercially, as long as the copyright notice and the license text stay with them. The license covers the original text in this repo. Third-party campaigns, names and trademarks mentioned in examples belong to their owners.

## Contributing

Open an issue if a skill gave bad advice, or a checklist is missing something that cost you a lease. Pull requests that add a skill should follow the same structure and use fictional examples only.
