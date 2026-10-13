# Repository Instructions

## Research journal

After every substantive research session, update both journal files before ending the session:

1. Update `docs/research_log.md` using the internal logging rules below.
2. Update `docs/public_updates.json` with a public-facing account of the same evidence-backed work.

A substantive research session changes or evaluates the project's research: for example, analyzing data, running or interpreting an experiment, revising a scientific model or hypothesis, or reaching an evidence-based finding. Repository setup, formatting-only changes, routine maintenance, and administrative work are not substantive research and must not create an entry.

### Internal research log

- Keep `docs/research_log.md` chronological and append new dated sections; do not rewrite or delete earlier records.
- Use the Los Angeles calendar date (`America/Los_Angeles`) in `YYYY-MM-DD` format.
- Record the work completed, evidence or outputs examined, relevant setbacks or limitations, what was learned, and next steps when the session supports them.
- Distinguish preliminary findings from validated conclusions, and do not invent results or explanations.
- If later evidence corrects an earlier entry, preserve the earlier entry and add an explicit dated correction.
- Do not record credentials, secrets, private correspondence, personal information, unpublished participant-level data, or local computer paths.

### Public website updates

- `docs/public_updates.json` must always be a valid JSON array.
- Each object must contain exactly these fields:
  - `id`: `SML-YYYY-MM-DD`
  - `project`: `SML`
  - `date`: the session date in `America/Los_Angeles`, formatted `YYYY-MM-DD`
  - `text`: one natural paragraph of 3–5 sentences, written in simple language using “we”
- Describe completed work, relevant setbacks, what was learned, and next steps only when supported by evidence.
- Clearly distinguish preliminary findings from validated conclusions. Do not invent results or explanations.
- Exclude private correspondence, personal information, credentials, unpublished participant data, and local computer paths.
- Keep one entry per project per date. If more substantive work happens on the same date, integrate it into that date's existing entry without removing collaborators' contributions.
- Preserve all previous entries. When later work corrects a prior update, explicitly describe the correction in the later entry rather than silently changing history.
- Do not backfill historical work from guesses.
- Validate the JSON after every edit.

Do not automatically commit or push journal changes. They travel with the project's normal commits.
