# survey-skill

> Pulse surveys that summarise themselves into team memory. Self-hostable. Apache-2.0.

**Status:** Coming v1.9 of [Tangerine](https://github.com/Tangerine-Teams-Intelligence/tma).

## What this will be

A source connector that runs lightweight async pulse surveys and writes structured results into team memory.

Send a 3-question Slack/Discord survey → collect responses async → AI extracts themes → writes summary to `memory/threads/<survey-name>.md` with provenance back to individual responses (anonymized).

Use cases:
- Weekly team sentiment check
- Post-mortem learning capture
- Pre-planning priority polling

## Why a separate repo

Surveys involve a different data model and UX from passive capture (Discord/Linear). Self-hostable independent of the main app.

## Roadmap

- v1.9: First release. Slack + Discord delivery, AI summary, integrates with Tangerine memory.

## License

Apache-2.0. Part of the [Tangerine](https://github.com/Tangerine-Teams-Intelligence/tma) family.
