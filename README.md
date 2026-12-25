# hadi-agent-skills

Original agent skills written from hands-on work building AI products in
Bangladesh: offline-first Android assistants, Bangla voice interfaces,
F-commerce operations, and websites that stay fast on low-end phones.

An agent skill is a small, focused playbook (a `SKILL.md` file) that an AI
coding or general-purpose agent loads when a task matches its description.
Instead of re-explaining the same hard-won constraints in every prompt —
thermal budgets, Bangla typography rules, cash-on-delivery realities —
the skill carries them once, in a form the agent can follow and check
against.

All content in this repository is original writing. The file layout and
frontmatter follow the open agent-skills conventions used by tools such
as the skills.sh ecosystem, so the skills drop into compatible agents
without modification.

## Skills

| Skill | What it covers |
| --- | --- |
| [offline-first-android-ai](skills/offline-first-android-ai/SKILL.md) | Local small-model routing, model download management, thermal/battery budgets, online failover, permission fences |
| [bangla-voice-assistant](skills/bangla-voice-assistant/SKILL.md) | Bangla speech recognition/synthesis realities, Bangla/English code-switching, wake words, captions, low-end device constraints |
| [f-commerce-order-workflows](skills/f-commerce-order-workflows/SKILL.md) | Bangladesh cash-on-delivery order confirmation, phone/address validation, return/cancel risk signals, courier handoff, honest seller metrics |
| [free-offer-verification](skills/free-offer-verification/SKILL.md) | Verifying free credits/plans against provider terms, card traps, eligibility, expiry, and never forging documents |
| [premium-bangla-web-design](skills/premium-bangla-web-design/SKILL.md) | Bangla typography rules, font pairing, motion that stays smooth on low-end Android, anti-generic design checks |
| [telegram-storage-drive](skills/telegram-storage-drive/SKILL.md) | Chunking large files under platform limits, checksums, resume, metadata index design, platform terms, encryption considerations |

## Install

With the skills CLI:

```bash
npx skills add abdullahalhadi325-svg/hadi-agent-skills
```

Or manually: copy any `skills/<name>/` folder into your agent's skills
directory (for example `~/.claude/skills/` or your project's skills
folder). Each skill is self-contained in a single `SKILL.md`.

## How these skills are written

Every skill follows the same shape so an agent can act on it quickly:

- **When to use** — the trigger conditions, stated plainly.
- **Workflow** — ordered steps with the decisions that actually matter.
- **Guardrails** — the failure modes and lines not to cross.
- **Output checklist** — how to verify the work before claiming it done.

## Contributing

Corrections from real-world use are welcome — especially device-specific
findings, Bangla speech examples, and courier/F-commerce operational
details. See [CONTRIBUTING.md](CONTRIBUTING.md). Please contribute
original writing only; do not paste text from other skill collections.

## License

[MIT](LICENSE) © 2026 Abdullah Al Hadi
