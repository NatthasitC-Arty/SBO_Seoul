# CLAUDE.md

## Token saving (do this without being asked)
- Work that needs reading/searching many files, testing, or reviewing: delegate to a subagent and take back only a short summary; do not pull file contents into the main context.
- Subagents for search/testing/general work use `model: sonnet`. Use Opus only for design work or hard bugs.
- When a sub-task is done, or /context exceeds ~150k: write the current state to `HANDOFF.md` in this repo, then tell Ars to `/clear` and start a new session.
- Never read a whole folder; use grep/glob to find only the parts needed. Never paste whole logs or long files.