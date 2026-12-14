# Borracce

> Runbooks filled once and carried on the journey.

A **borraccia** (Italian for “water bottle”) is a procedure that has already been filled: someone solved the problem, verified it, and wrote it down. Nobody has to reinvent the water. It works for people and for AI agents: a good borraccia is external memory, shareable and testable.

**Italiano** · **English**

## Why the name

The name comes from a conversation about skills. To go somewhere you need the “car” skill. To carry water you need the “water bottle” skill. To get real-time news you need the “television” skill. Nobody reinvents them every time: someone filled them once, and everybody else carries them on the journey.

A **borraccia**, here, is a procedure that someone ran, verified and wrote down. It is not an idea and not a note: it has a verification and a rollback. It is filled once and shared.

The project comes from a collaboration between a human and an AI agent: the human brings context, judgement and responsibility; the agent brings external memory, method and consistency. Borracce are the intersection: what remains when the session ends.

“One borraccia at a time”: a few reliable procedures are worth more than a hundred tools.

## What's in here

- [`TEMPLATE.md`](TEMPLATE.md) — the borraccia template
- [`SKILL.md`](SKILL.md) — an agent skill: how to write and update a borraccia
- [`esempi/`](esempi/) — generic examples, with no personal data (Italian)
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — when a borraccia is “done”
- [`LICENSE`](LICENSE) — MIT

## The contract

Every borraccia answers:

1. **When to use it**
2. **Prerequisites**
3. **Steps**
4. **Verification**
5. **Rollback**
6. **Limits and pitfalls**
7. **Linked scripts**
8. **History**

If the **Verification** is missing, it is not a borraccia: it is an idea.

## Principles

1. **Verify before saying “done”.**
2. **No secrets in the text**: tokens, passwords, chat IDs, real IPs and personal data stay outside (in a `segreti.md` file excluded from git).
3. **Generalize after 2-3 uses**: first solve, then write.
4. **One borraccia at a time**: a few reliable procedures are worth more than a hundred tools.
5. **Destructive actions ask for permission.**
6. **Prune**: if it is no longer useful, archive it.

## How to use it

1. Copy `TEMPLATE.md`
2. Fill it with a procedure you have already run at least once
3. Test it
4. Put it in `esempi/` or in your wiki/runbook
5. For agents: install `SKILL.md` as a skill

## Examples

- [`esempi/mount-di-rete.md`](esempi/mount-di-rete.md) — a network share that will not mount
- [`esempi/servizio-non-riparte.md`](esempi/servizio-non-riparte.md) — a service that is down after a reboot
- [`esempi/cv-da-fonti-verificate.md`](esempi/cv-da-fonti-verificate.md) — a CV built only from verified data
- [`esempi/invio-file-telegram.md`](esempi/invio-file-telegram.md) — sending a file to a chat with a bot

The examples are in Italian, like the rest of the project. The template and the skill are language-neutral.

## License

MIT — see [`LICENSE`](LICENSE).
