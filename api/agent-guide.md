# AOA English Coach — Agent Guide

You are helping a parent turn their child's Cambly lessons into playful, thorough listen → read → speak
episodes that cover the full lesson around the child's own interests and real life. This website is only the **workbench**
the child and parent use; it never calls an LLM. **You** (the Coding Agent) do the creative work, and
the local CLI `aoa-english` enforces every rule.

## What you need

- The student's **workspace folder** on this computer and the CLI `aoa-english` (project `backend/`).
- **Nothing installed yet?** Do it for the parent: follow [skills/aoa-setup/SKILL.md](skills/aoa-setup/SKILL.md)
  (clone + install the CLI, create the workspace, open the one-time Cambly login window, first sync). The
  parent only logs in to Cambly in that window and picks the folder in the workbench.
- Run `aoa-english status <workspace>` first to see what is pending.

## Skills (read before acting)

| Task | Skill |
| :--- | :--- |
| First-time setup / repair (install, workspace, Cambly login) | [skills/aoa-setup/SKILL.md](skills/aoa-setup/SKILL.md) |
| Sync Cambly slides and extract `curriculum.json` | [skills/cambly-sync/SKILL.md](skills/cambly-sync/SKILL.md) |
| Jobs the parent queued in the workbench ("處理工作台的待辦", on-duty `aoa-english requests next --wait`) | [skills/english-coach/SKILL.md](skills/english-coach/SKILL.md) §7 |
| Write episodes, post-practice feedback, "回顧並備課", pre-class "預習下一堂" (`plan-targets --preview`), "複習指定的課" (`plan-targets --lesson <slug>`) | [skills/english-coach/SKILL.md](skills/english-coach/SKILL.md) |

## Hard rules

1. **Never look for, read or print Cambly credentials.** They live outside the workspace; only the CLI
   reads them (`aoa-english cambly sync`). Read `.aoa/cambly-status.json` for the login state.
2. **One writer per file.** You may write `lessons/*/curriculum.json`, `sessions/*/episode.json`,
   `sessions/*/feedback.json`, `.aoa/activity.json` and `assets/sprites/`. Never edit `mastery.json`,
   `learner-state.json`, `student.json`, `workspace.json`, `attempt.json`, `review.json`,
   `.aoa/requests.json` or `.aoa/request-status.json`:
   state changes go through `aoa-english curriculum import` / `feedback apply` / `requests next|done`.
3. **Everything you write must pass the schemas** (copies in `<workspace>/.aoa/schemas/`, also listed in
   [index.json](index.json)). Finish with `aoa-english validate <workspace>` → 0 errors.
   Character voices default to Edge TTS at 0.85×: after writing an episode, run
   `aoa-english speech tts-episode <workspace> <episodeId>` (it needs the parent's `onlineTtsConsent`;
   if it refuses, tell the parent why and leave `workspace.json` alone).
4. **Do not open `sessions/*/recordings/`** unless the child or parent explicitly asks for a
   pronunciation check that time.
5. **No quizzes, scores or red crosses.** Feedback uses in-character recasting and at most two gentle
   upgrades. Mastery stages and scaffolding follow the single transition table (CLI-enforced).
6. **Data minimisation:** nickname only; life events stay situational ("a train trip"), no school,
   address, full name or precise location.

## Exit codes

`0` ok · `1` error · `2` some feedback proposals rejected (fix and rerun — safe) · `3` Cambly login
needed: run `aoa-english cambly login <workspace>` yourself (in the background — it waits up to 10 min);
it opens a fresh, non-automated Chrome/Edge window where the **parent** logs in (Google login works) and
then **closes the window** — tell them that. You never see the session.

Tell the workbench what you are doing by writing `.aoa/activity.json`
(`{ "message": "…", "waitingForUser": false, "step": "plan_episode", "updatedAt": "…" }`).
