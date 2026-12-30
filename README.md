# NovaPay: AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

**Read the full story on Medium:** [The server that paid merchants twice](https://medium.com/@dave.maloney/the-server-that-paid-merchants-twice-what-my-ai-agents-found-on-an-undocumented-aws-platform-377b3795c2ea)

![Solution architecture](Architecture.png)

*Adapted from the bootcamp's diagram to match my run.*

## The problem
NovaPay is a fictional payments company from a hands-on bootcamp, running for real in my own AWS account: a serverless
app plus one legacy EC2 server that pays the merchants every evening. There was no documentation, no inventory, and
the previous admin was gone. The ask: "Tell me what we have."

## What I did
- Directed AI agents in Claude Code, each defined as a file in `.claude/agents/`, with a `CLAUDE.md` that sets the
  rules: look only, never print a secret, plan first and wait for my OK.
- Mapped the legacy server through AWS Systems Manager (Run Command, no SSH) and the serverless side in CloudWatch.
- Had a second agent, `security-reviewer`, review the runbook, and applied the corrections before anyone used it.

## Results
Five operational risks, each matched to a row of the platform's status page and listed by priority:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Payouts job scheduled twice | two files in `/etc/cron.d` | $2,175.33 sent by mistake over 7 evenings |
| 2 | SSH and an old admin page open to the internet, with root login allowed and a fixed password | security group, `sshd` settings | A break-in could change payouts or expose data |
| 3 | Backups stopped 46 days earlier, and the backups bucket is empty | backup script, local copies, S3 listing | Payout history could be lost for good |
| 4 | Disk 93% full from a debug log nothing trims | `df -h` through SSM | When it fills, the payouts stop |
| 5 | The API has no alarm | CloudWatch alarms | If checkout breaks, nobody is told |

- [Inventory](ops/INVENTORY.md): what exists and what is wrong, with the command and output behind each finding.
- [Runbook](ops/RUNBOOK.md): one card per risk, with symptom, confirmation, safe fix, check and who to call.
- [Findings](ops/FINDINGS.md): one page for the manager, ordered by risk.

The fixes are proposed, not applied. The public receipts bucket shown on the status page was not inspected.

### What the security review changed in the runbook
- Undo steps no longer reopen the ports to the whole internet or restart the admin page with its old password.
- The disk cleanup streams its copies to S3 instead of writing them to a disk that is already 93% full.
- The confirmation steps no longer risk printing secrets.

## Evidence
| What it shows | Screenshot |
|---|---|
| A plan from the agent, and my approval | ![plan](01-plan-and-go.png) |
| The agents and `CLAUDE.md` in the repo | ![agents](02-agents-and-claude-md.png) |
| The disk finding, with the read-only commands run through SSM and their output | ![ssm](03-ssm-commands.png) |
| The payouts page: the same amount sent twice in the same second, once from each cron file | ![payouts](04-double-payouts.png) |
| A runbook card, for the double payouts | ![runbook](05-runbook-card.png) |
| The top two findings, each quoting its row on the status page | ![findings](06-findings.png) |

## What I learned
- **Learn the landscape before you change anything.** We mapped what was there, identified the issues and planned how to
  address each one. No fix has been run yet. Remediation comes next, once you know what you're touching.
- **Your run won't look exactly like the demo.** Claude Code behaved a little differently when I switched modes, and I
  saw more errors than I expected. Most were small hiccups that a follow-up prompt, or the agent itself, worked around.
- **I'm not sure we needed every artifact.** The inventory, runbook and findings overlap. I'd prefer one concise source
  of truth, with each document produced from it at the same time.

---
Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
