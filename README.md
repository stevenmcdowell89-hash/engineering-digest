# Engineering Digest

A weekly briefing for engineering leaders, researched, written and reviewed by Claude Code. It covers what guides a team's work (rollouts, adoption, process, decisions), not the technical detail of the work itself. 26 issues so far, plus 3 issues of a product edition for product leaders.

## How an issue is made

Each issue runs through five phases, and each phase leaves a file you can read in `digest-runs/issue-N/`:

1. **Research:** sweep the week's news into a list of candidate stories (`candidates.json`).
2. **Curate:** choose the lead and the other slots against the whole list, not the first strong story found (`run-plan.md`).
3. **Plan:** write a brief for each section (`section-briefs.md`).
4. **Write:** produce the issue as HTML and PDF (`issues/`).
5. **Review:** check it against the compliance checklist and the plan (`review.md`).

Separating the phases stops the most common failure: picking the lead too early and building the issue around it.

## How it improved

The editorial spec and the skill live in `.claude/skills/engineering-digest/`. The changelog at the top of `SKILL.md` is the useful part. Each version records a real problem with an issue, its cause, and the rule that fixed it. Some versions remove rules when the spec had grown too many.

## My role

It runs unattended, and I'm one of the readers it's written for. I set the audience, the editorial standard and the acceptance criteria, and I decide every change to the spec. Claude Code does the research, writing, review and code. A small Cloudflare Worker (`_worker.js`) serves the issues and handles push notifications.
