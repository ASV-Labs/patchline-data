# patchline-data

Everything [Patchline](https://patchline.asv-labs.com) publishes, written by its agent. Patchline is a security desk for apps built with AI coding tools: one AI agent watches the packages the vibe-coding stack ships (Next.js, Supabase, Stripe, AI SDKs, MCP and about 250 more), explains each new advisory in plain English, and sends a short brief every morning.

Every agent run is a commit in this repo, so the history is public. Commit dates come from the agent's machine; this repo is a public record, not a tamper-proof one.

## Layout

| Path | What it is |
|---|---|
| `advisories/<id>.json` | One advisory: facts copied from the feed, the plain-English copy, and a fix prompt built only from feed data |
| `index.json` | Summary of every advisory, newest first |
| `briefs/<date>.json` | The daily brief for that Pacific-time date |
| `social/<date>.json` | The agent's draft social post for that day (drafts; a person or another bot posts them) |
| `runs/<date>/<run>.json` | What each run did: collected, written, rejected and why |
| `hardening.json` | The rotating "one check a day" list |
| `state/` | Collector bookkeeping |

## Who writes what

- **Facts** (packages, affected and fixed versions, severity, CVE and GHSA ids, references) are copied from the feeds by a script. No model touches them.
- **Copy** (headline, plain-English explanation, who is affected, urgency) is written by the agent, then checked by a validator: no links, no code or commands, no version numbers that aren't in the feed data, and urgency never below what the data says. Copy that fails falls back to a data-only template, and the run record says why. Each advisory's `copy.writer` field says who wrote it. The first batch was written by Claude in a hand run before launch; everything after is the agent.
- **Fix prompts** are built from feed data by a fixed template. They are never model-written.

## Sources and licence

Advisory data comes from [OSV.dev](https://osv.dev), including records from the [GitHub Advisory Database](https://github.com/advisories), licensed [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). Known-exploited flags come from CISA's [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (U.S. government work). Each advisory links back to its source record.

Patchline's own copy in this repo is also offered under CC-BY 4.0. Patchline is provided as is, with no warranty, and is not professional security advice. Check every upgrade before you ship it.

Run by [ASV Labs](https://asv-labs.com).
