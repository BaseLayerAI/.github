## What changed

<!-- One or two sentences. Link the issue if there is one. -->

## How it was tested

<!-- Commands run, output observed. "CI passes" alone is not a test for agent behavior —
     say what you exercised locally (dry run, replay, unit tests, bash -n, etc.). -->

## Checklist

- [ ] **Touches secrets or auth?** If this PR changes how credentials, tokens, cookies, or allowed senders/recipients are read or validated, call it out explicitly above.
- [ ] No secret values anywhere in the diff, description, or attached logs.
- [ ] New/changed env vars are reflected in `.env.example` **and** the README env table.
- [ ] Docs updated (`README.md`, `docs/RUNBOOK.md` where present) if behavior or schedule changed.
- [ ] Conventional-commit PR title (this becomes the squash commit).
