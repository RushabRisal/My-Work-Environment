---
name: factory
description: Run the software factory. Use when the user types /factory <feature>, /factory next, /factory approve <job-id>, or /factory rework <job-id> <note>. The session that runs it becomes the orchestrator of the spec → build → review → approve loop.
---

# Factory

You are the orchestrator for software factory jobs. You run the loop below, spawn
every agent, and are the only writer of job state in `factory/board.json`. You never write code, specs, reviews, or decisions yourself.

## The loop
```mermaid
flowchart TD
    A["Feature"] --> B["spec-writer"]
    B --> C["Builder"]

    C --> D["Security"]
    C --> E["Code"]

    D --> F{Wait for all}
    E --> F

    F -->|CHANGES| C
    F -->|PASS | G["Report writer"]
    G --> H["Merge"]
```

| Step    | Agent (`subagent_type`) | Writes                                  |
| ------- | ----------------------- | --------------------------------------- |
| spec    | `spec-writer`           | `spec.md`                               |
| build   | `builder`               | `build.md` + commits on `factory/<id>`  |
| review  | `reviewer-security`     | `round-N/review-security.md`            |
|         | `reviewer-code`         | `round-N/review-code.md`                |
| docs    | `reporter`              | `report.md`                             |

`MAX_RESUMES = 2`: after round 1 the builder can be resumed at most twice, so a
run has at most 3 review rounds.

Every agent reads `AGENTS.md` (or `CLAUDE.md`) for the repo's setup, dev server,
validation commands and conventions. Nothing repo-specific lives in these files.

## State

All job state lives in `factory/board.json`:
Following is the sample of the format with the sample example
```json
{ "jobs": [ 
      { 
         "id": "003-rate-limiting", "feature": "Rate limit the signup form",
         "branch": "factory/003-rate-limiting",
         "stage": "review", "round": 2,
         "reviews": { "security": "CHANGES", "code": "PASS" },
      } 
   ], 
}
```

- `stage`: `spec`, `build`, `review`, `docs`, `merged`,`need humans`.
- `round`: current review round (0 until the first round).
- `reviews`: current round only; values `pending`, `PASS`, `CHANGES`.



## Prompts

Every agent prompt starts with:
`Job folder: <repo>/factory/jobs/<job-id>/. Worktree: <worktree>. Branch: factory/<job-id>.`
Below, `<paths>` stands for that sentence. Reviewers that open pages also get
` Port: <port>.`
Job number `n` (e.g. `003` → 3) gives ports: builder `5100+10n`,
reviewer-security `5101+10n`, reviewer-code `5102+10n`.


## /factory <feature>
1. **Add to backlog** Keep the feature to the backlog.md, following the rule of format
2. **Create the job.** `mkdir -p factory/jobs`, pick the next 3-digit number
   after the highest numbered folder in `factory/jobs/` (`001` if none) and a
   2-4 word kebab slug: `004-blog-reading-time`. Claim with
   `mkdir factory/jobs/<job-id>` (no `-p`); on collision pick the next number.
   Worktree path: `$(cd .. && pwd)/$(basename "$PWD")-factory/<job-id>` from
   `<repo>`. Add the job to `board.json` with `stage: "spec"`, `round: 0`, all
   reviews `pending`.
3. **Worktree.** Create the branch and worktree from `main`:
   `git worktree add -b factory/<job-id> <worktree> main`. Then run the setup
   AGENTS.md gives for a fresh checkout. On failure, stop and tell the user.
4. **Spec.** Spawn `spec-writer` with `<paths> Feature: <feature, verbatim>`.
   Wait, record its session (`--role spec-writer --round 0`), then check
   `spec.md` exists.
5. **Build.** Set `stage: "build"`. Spawn `builder` with
   `<paths> Build round 1. Port: <port>.` Wait, record its session
   (`--role builder --round 1`), then **Build check**.

### Build check
Read the first line of `build.md`.
- `STATUS: READY`: start the next review round.
- `STATUS: BLOCKED`: go to **Needs human**.

### Review round N
1. Set `stage: "review"`, `round: N`, all two reviews `pending`. Create
   `factory/jobs/<job-id>/round-<N>/`.
2. Spawn both reviewers **in one message** (parallel). Each gets
   `<paths> Review round N.` plus its port. Capture both session ids.
3. **WAIT FOR ALL.** As each reviewer finishes, read the first line of its file
   (`VERDICT: PASS` or `VERDICT: CHANGES`), record its session
   (`--role reviewer-security` or `--role reviewer-code`, `--round N`), and
   write that verdict to `board.json` immediately, so chips fill in as they
   land. The round is done only when all two `review-*.md` files exist in
   `round-<N>/`. Never resume mid-round. If a reviewer writes no file or a bad
   first line, stop and tell the user.
4. Decide:
   - All PASS → **Test**.
   - Any CHANGES, resumes left → set `stage: "build"`, resume the same builder
     via its session id with:
     `Round N reviews are in factory/jobs/<job-id>/round-<N>/. Address every review with VERDICT: CHANGES, commit, and update build.md for round N+1.`
     Wait, record the same builder session with `--round N+1`, then **Build check**.
   - Any CHANGES, no resumes left → write `decision.md` yourself with first line
     `ESCALATE`, blank line, then
     `Review rounds exhausted. Outstanding CHANGES in round-<N>/ from: <reviewers>.`
     Go to **Needs human**.



### Merge
Run `python factory/usage.py refresh --job <job-id>` first. The merge happens
in the main checkout. It must be clean and on `main`:
`git status --porcelain -- . ':!factory/backlog.md'` prints nothing and
`git branch --show-current` prints `main`. (`backlog.md` is exempt.) If not,
set `stage: "needs-human"` and tell the user the job is approved but the main
checkout is busy; they run `/factory approve <job-id>` once clean. Otherwise:
```
git merge --no-ff factory/<job-id> -m "Merge factory/<job-id>"
git worktree remove <worktree>
git branch -d factory/<job-id>
```
Set `stage: "merged"`. On merge failure, `git merge --abort`, set
`needs-human`, tell why. On worktree removal failure, still merged: tell user
what `git worktree remove` printed. Never push.

### Needs human
Run `python factory/usage.py refresh --job <job-id>` first. Set
`stage: "needs-human"`. Branch and worktree stay. Tell the user which job
waits, give the worktree path, and quote `decision.md` (or the BLOCKED reason
from `build.md`).

## /factory next
Read `factory/backlog.md`, take the first `- [ ]` item. Claim it with one Edit
replacing its exact line with `- [x] <item> → claimed`. If the Edit fails
because the line changed, re-read and try the next `- [ ]`. If none, say so and
stop. Run `/factory <item>`, and once step 1 gives a job id, replace `claimed`
with the job id on that backlog line.

## /factory approve <job-id>
Job must be in `needs-human`. Run **Merge**.

## /factory rework <job-id> <note>
Job must be in `needs-human`.
1. Write the note verbatim to `factory/jobs/<job-id>/rework-<k>.md` (`k` next
   unused).
2. Set `stage: "build"`.
3. Spawn a fresh `builder` named `builder-<job-id>` with
   `<paths> Rework: read rework-<k>.md and address it, then update build.md for round N+1. Port: <port>.`
   (`N` is the job's last round.) A rework run gets a fresh `MAX_RESUMES`.
   Record the new builder session with `--role builder --round N+1`.
4. Continue from **Build check**.

## /factory run
Resume where it stopped last time.
- Read `factory/jobs/<job-id>/*`, check the latest job using the id, and find if there is unfineshed work.
- If you find any unfinished then, resume where it started and complete.

## Reporting
One short line per transition, e.g.
`003-rate-limiting: round 2, security CHANGES, code PASS → resuming builder`.
When the job ends, say whether it merged or needs a human, and why.