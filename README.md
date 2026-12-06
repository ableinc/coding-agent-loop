# coding-agent-loop

An autonomous daemon that picks up labelled GitHub issues, has Claude Code implement them in an
isolated git worktree, and opens a **draft** pull request for you to review. It never merges
anything.

```
gh search issues --label agent-ready          gh search prs --author <bot>
        │                                              │
        ▼                                              ▼
   claim (SQLite lease, one issue per repo at a time, shared with the PR path)
        │                                              │
        ▼                                              ▼
   git worktree ──▶ claude -p --output-format stream-json
        │                                              │
        ▼                                              ▼
   run the repo's tests ──▶ commit ──▶ push ──▶ gh pr create --draft   react 👀 ──▶ push ──▶ react 👍
```

## Web Interface (optional)

**Dashboard**

![coding agent loop ui](./screenshots/coding-agent-loop-ui.png)


**Runs**

![coding agent loop ui 2](./screenshots/coding-agent-loop-ui-2.png)

## Table of contents

- [What this is](#what-this-is)
- [Principles](#principles)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [CLI flags](#cli-flags)
- [How work is selected](#how-work-is-selected)
- [Verification](#verification)
- [Lifecycle of one issue](#lifecycle-of-one-issue)
- [Prompts](#prompts)
- [How Claude Code is invoked](#how-claude-code-is-invoked)
- [Responding to PR comments](#responding-to-pr-comments)
- [Configuration reference](#configuration-reference)
  - [config.json](#configjson)
  - [Migrating config.json](#migrating-configjson)
  - [models.json](#modelsjson)
- [Embedded defaults](#embedded-defaults)
- [When it stops](#when-it-stops)
- [Control API](#control-api)
- [Web interface](#web-interface)
- [Discord notifications](#discord-notifications)
- [Safety boundaries](#safety-boundaries)
- [Deploying with systemd](#deploying-with-systemd)
- [Layout](#layout)
- [Tests](#tests)
- [Troubleshooting](#troubleshooting)

## What this is

You label a GitHub issue `agent-ready`. The daemon finds it, checks out a fresh git worktree, and
first has Claude Code produce a **plan** — posted as an issue comment, no edits made. A human reviews
the plan and replies `implement` to approve it (or anything else, which sends it back for a
revision). Only then does the daemon run the actual change, run the repository's own test suite
against whatever Claude wrote, push a branch, and open a **draft** PR that says what happened —
including if the tests failed. A human reviews and merges (or doesn't). The daemon never pushes to
`main`, never merges, and never touches an issue that isn't opted in.

**Use case:** a backlog of well-scoped, low-risk issues (bug fixes, small features, chores) across
repositories you own, that you'd rather review as a diff than write yourself — worked on
continuously, in the background, using Claude subscription usage that would otherwise sit idle.

**Not the use case:** anything you want merged without a human reading it; large, ambiguous, or
architecturally significant changes; anything security- or compliance-sensitive that shouldn't be
handed to an agent running `--permission-mode bypassPermissions`.

## Principles

- **Never merges.** Every deliverable is a draft PR. The daemon's authority ends at "opened for
  review."
- **Opt-in per issue, veto per repo.** Discovery is org/user-wide, but nothing is touched unless it
  carries the trigger label, and `exclude_repos` overrides even a labelled issue.
- **The harness owns git and GitHub, not the agent.** Claude is told — in its system prompt — not to
  push, open PRs, or comment. All mutation is done by Go code outside the model's control, after
  the fact, over commands the model doesn't have the ability to run.
- **Usage-limit-aware, not schedule-aware.** There is no time-of-day window and no cost budget — the
  loop runs continuously and stops only when Claude actually reports a rate/usage limit, or when you
  pause it. This is a deliberate trade-off: it uses subscription usage that would otherwise be idle,
  including while you're working. `POST /pause` is the brake.
- **GitHub is the record; SQLite is a cache and a lease table.** What was planned, approved, and
  delivered lives in the issue's own comments, so throwing the database away costs some redundant
  API reads and nothing else. The `claims` table with lease expiry is what prevents two workers
  doing the same issue at once; labels are a human-readable mirror and can be edited mid-run
  without corrupting anything.
- **Everything autonomous is inspectable.** Every run is logged to a JSONL transcript and a SQLite
  row with cost, tokens, and outcome; the control API exposes all of it.

## Requirements

- Go 1.26+
- [Claude Code](https://claude.com/claude-code) authenticated with a subscription (`claude`)
- [GitHub CLI](https://cli.github.com) authenticated with `repo` and `read:org` (`gh auth login`)
- `git`

Verify all of it at once:

```sh
make check
```

## Quick start

```sh
cp config.example.json config.json   # then edit github.owners
make build
make dry-run                         # one pass, free: reports what it would do, runs nothing
make run                             # start the daemon
make install                         # install as a system daemon
sudo systemctl status coding-agent-loop.service # check status of process
sudo journalctl -u coding-agent-loop # check system daemon logs (or at ~/.agent-loop/logs/)
```

Label an issue `agent-ready` in one of the repositories you own. The next poll posts a plan as a
comment on the issue; reply `implement` on that comment to have the daemon carry it out.

`make build` (and everything that depends on it — `check`, `run`, `once`, `dry-run`, `install`,
`print-service`) refuses to run unless `config.json` and `models.json` are both present at the repo
root, and prints a summary of the settings it found in each (label, owners, poll/search settings,
concurrency, whether Discord is enabled, and the model ladder) before compiling. Secrets like
`discord.webhook_url` are deliberately left out of that summary. This check isn't just a courtesy:
`go:embed` compiles these two exact files into the binary (see
[Embedded defaults](#embedded-defaults)), so the build genuinely cannot succeed without them — the
check exists to fail with a clear message before `go build` fails with a less helpful one. Unlike
the `CONFIG`/`MODELS` variables used elsewhere in this Makefile (which only set which file the
*built binary* reads via `--config` at runtime), the files checked and embedded here are always the
literal `config.json`/`models.json` at the repo root — that pairing can't be parameterized.

## CLI flags

All flags on the built binary (`bin/coding-agent-loop`, or via `make run` / `make once` / `make dry-run`):

| Flag              | Default       | Effect                                                                   |
| ----------------- | ------------- | ------------------------------------------------------------------------ |
| `--config`        | *(none)*      | path to the configuration file; if omitted, looks for `config.json` next to the binary, then falls back to the config embedded at build time — see [Embedded defaults](#embedded-defaults) |
| `--once`          | off           | run a single discovery pass, then exit (no server)                       |
| `--dry-run`       | off           | report what each issue would get and do none of it — **no Claude run, no clone, no mutation, no cost** |
| `--no-mutate`     | off           | really run Claude (**this uses subscription usage**) but push nothing, open no PR, and edit no issue |
| `--log-level`     | `info`        | `debug`, `info`, `warn`, or `error`                                      |
| `--no-server`     | off           | do not start the control API                                             |
| `--check`         | off           | run start-up checks (binaries, auth, config) and exit                    |
| `--install`       | off           | install + enable + start the systemd unit; **must run as root**          |
| `--uninstall`     | off           | stop, disable, and remove the systemd unit and `/opt/coding-agent-loop`; **leaves all data in place**; **must run as root** |
| `--purge`         | off           | only with `--uninstall`: also delete the configured workspace/logs/state paths and the dedicated service account's home |
| `--print-service` | off           | print the embedded systemd unit to stdout and exit; no privileges needed |
| `--migrate-config` | off          | rewrite `--config` to the current `config.json` schema, in place; see [Migrating config.json](#migrating-configjson) |

`--dry-run` and `--no-mutate` answer different questions and cost very different
amounts. `--dry-run` is a rehearsal of the *decisions*: it fetches each issue,
works out the phase, looks for a pull request that already covers it, picks the
model, and prints that — in seconds, without claiming the issue, writing to the
database, cloning anything, or spending a token. Use it to check that the loop
would do what you expect. `--no-mutate` is a rehearsal of the *work*: Claude
really runs, in a real worktree, and really costs usage; only the push, the PR,
and the issue edits are suppressed. Use it to check what Claude actually
produces.

## How work is selected

An issue is worked only if **all** of these hold:

- it carries the trigger label (`github.label`, default `agent-ready`) and is open
- its repository is not in `github.exclude_repos`
- no other issue in that repository is currently in flight
- it is not currently backing off after a failure (`run.retry_backoff`)
- no pull request already covers it, in any state — open, merged, or closed
- the issue's comment history says it's this issue's turn to be worked (see below)

**The issue's own comments are what decide the phase**, not a label or a database column. Every
comment the daemon posts is tagged with an invisible HTML marker, so it can tell its own narration
apart from a human reply:

- A pull request has already been announced on the issue → **done**: the work was delivered, so
  nothing is re-done. The trigger label is taken off, which is the last time the issue is seen.
  Comment `implement` again to ask for another attempt.
- No plan comment yet → **plan**: post a plan, then stop.
- A plan is posted and nothing from a human has followed it → **wait**: do nothing this poll. This
  costs one `gh issue view` per poll, never a claim, a worktree, or a Claude run.
- The newest human reply after the plan is exactly `implement` (trimmed, case-insensitive) →
  **implement**: run the actual change.
- The newest human reply after the plan is anything else → **plan**: treat it as feedback and post a
  revised plan.

**The database is disposable; GitHub is not.** Delete `state.db` and the daemon still will not re-plan
an issue that has a plan, re-implement one that has a pull request, or discard an approval a human
already gave — every one of those facts is recovered from the issue itself. The plan body is read
back out of its own comment when the store has none, and a pull request that exists but was never
linked to its issue is adopted: recorded, given a `Closes #<n>` line if it lacks one, announced on
the issue, and labelled done. SQLite is a cache and a lease table, not the record of what happened.

Labels mirror this state (`agent-planned` while waiting on a reply, `agent-working` →
`agent-done` / `agent-failed` around a run), but the issue's own comments are the source of truth —
labels can be edited by humans mid-run, comment history cannot.

Label edits are reconciled rather than fired blindly: the issue's current labels are read first, the
edit is reduced to what actually changes, a status label the repository does not define yet is
created on the fly, and a rejected combined edit is retried label by label. `gh issue edit` fails
the *whole* call on one unknown or not-actually-present label, which would otherwise leave an issue
carrying a stale `agent-working` long after the run ended. Every failed edit is logged, recorded as
a `labels_failed` run event, and reported to Discord.

Discovery is parallel across repositories; within one repository, work is serial (one issue in
flight at a time), controlled by `run.max_concurrent_repos`.

## Verification

The test command is the repository's own, never a built-in assumption about it. `verify.commands`
takes an explicit per-repo command; otherwise `verify.auto_detect` reads the worktree: a `Makefile`
with a `test:` target wins (it is the repo's own opinion about how it is tested), then `go.mod`,
then a `package.json` with a `test` script, then `Cargo.toml`, then `pyproject.toml`/`pytest.ini`/
`tox.ini`. Nothing recognisable means nothing is run.

Three outcomes are distinguished, because they mean different things to a reviewer:

| Outcome       | Meaning                                                                            |
| ------------- | ---------------------------------------------------------------------------------- |
| `passed`      | the command ran and exited zero                                                     |
| `failed`      | the command ran and exited non-zero — the change is suspect                         |
| `unavailable` | the command could not be run at all — **the environment is wrong, not the change**  |
| `skipped`     | no command was configured or detected                                               |

`unavailable` exists because the two failure modes are easy to confuse and expensive to confuse.
A daemon started by systemd inherits `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
— which contains no language toolchain — so a repository that tests itself perfectly well from a
login shell fails with `make: go: No such file or directory`. Reporting that as "tests failed"
blames the agent's code for the operator's `PATH`. The installed systemd unit sets a `PATH` covering
the usual install locations, and `GOCACHE`/`GOMODCACHE` under `~/.agent-loop/cache` (the unit makes
`$HOME` read-only, and Go's caches default to `$HOME`). Anything beyond that goes in `verify.env`.

**Your repository must build from a clean checkout.** The agent works in a fresh `git worktree`, so
anything gitignored is absent there. This repository learned that the hard way: `embedded.go` has
`//go:embed config.json` while `config.json` is gitignored, so a clean checkout failed to compile
with `pattern config.json: no matching files found` — every compiling `make` target now depends on
`embed-ready`, which creates it from `config.example.json`.

## Lifecycle of one issue

1. **Discover** — `gh search issues --label <label> --state open` scoped to `github.owners`, minus
   `exclude_repos`. Any result naming a repository outside `github.owners` is dropped and logged as
   an error rather than acted on — this is checked independently in the `gh` client, at the top of
   discovery, and again before an issue is claimed, so a `gh` bug, flag regression, or stale search
   index can never lead to work on a repo the daemon doesn't own. The issue is fetched and its
   comments decide the phase (done, plan, wait, or implement) before anything is claimed. An issue
   already covered by a pull request is adopted rather than worked: the PR is recorded, linked to
   the issue if it was not already, and the issue is labelled done.
2. **Claim** — an atomic SQLite insert with a lease (`run.lease`); losing the race means another
   worker already has it. The issue gets the `agent-working` label and a `runs` row.
3. **Workspace** — the repo is cloned once (checkout-less) into `workspace.repos_root`, then a
   `git worktree` is added under `workspace.root` on a fresh `agent/issue-<n>` branch off the
   default branch. Both the plan and implement phases get this same worktree; the plan phase just
   never writes to it.
4. **Plan** (skipped once approved) — `claude -p --permission-mode <claude.plan_permission_mode>
   --max-turns 40` (`claude.plan_permission_mode`, `claude.plan_max_turns`) is handed the issue and told to produce a plan, not a change. Its final message is saved to SQLite
   and posted as an issue comment naming the files and approach it would take. The issue gets the
   `agent-planned` label and the run ends there — no commit, no verify, no push, no PR. Any human
   reply that isn't exactly `implement` triggers another plan pass that revises it against that
   feedback. An issue that also carries `github.human_planned_label` skips this Claude run entirely:
   the issue body itself is adopted as the plan verbatim (no clone, no worktree), posted and saved
   the same way, so the only thing a human still has to do is reply `implement`.
5. **Run Claude** (once approved) — `claude -p --output-format stream-json --permission-mode
   bypassPermissions`, scoped to the worktree, with a system prompt that hands over the issue and the
   approved plan and forbids git/GitHub mutation. The lease is renewed periodically while the run is
   in flight. The CLI's session ID is recorded against the run and the issue as soon as it is
   announced — before any result, so a killed or timed-out run still leaves one behind — and is
   queryable later via `GET /sessions`.
6. **Verify** — the repository's own test command runs (auto-detected, or from `verify.commands`).
   A failing suite does **not** block the PR — it's a draft either way, and the failure is reported
   in the PR body so a human sees it immediately. A command that could not be run at all is
   reported separately from one that ran and failed (see [Verification](#verification)).
7. **Deliver** — the remote is re-checked, then pushed; a draft PR is opened with `Closes #<n>`,
   verification result, model used, and cost; the issue is commented with the PR link;
   `agent-working` and `agent-planned` are swapped for `agent-done` or `agent-failed`. Every commit on
   the branch — whether made by the harness or by Claude itself during step 5 — carries the
   `git.author_name`/`git.author_email` identity, not your own; the PR itself is still opened under
   the `gh` token's account, since that is a GitHub-level attribution the identity config does not
   touch.
8. **Cleanup** — the worktree is removed (kept on disk if `workspace.keep_failed` and the run
   failed, for post-mortem). The claim is always released, on every exit path.

Failures are retried indefinitely behind an exponential back-off: `run.retry_backoff` after the
first failure, doubling with each consecutive one, capped at `run.retry_backoff_max`. Each attempt
starts one rung lower on the `models.json` ladder, wrapping back to the top once the ladder has been
walked. **Nothing is abandoned for failing too often** — an issue that keeps failing gets slower, not
dropped, so it is never left stale. The trigger label remains the only thing that decides whether an
issue is worked at all: remove `agent-ready` to stop the retries.

A usage limit hit mid-run is recorded as `deferred` — neither an attempt nor a failure, so it
neither extends the back-off nor drops the issue down the ladder.

## Prompts

All prompt text lives in `internal/orchestrator/prompt.go` — nowhere else. Each phase gets a
system prompt (the harness's rules) and a task prompt (the actual issue/plan/comment content),
built by one function apiece:

| Function                | Used for                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------- |
| `systemPrompt`           | system prompt for the implement run — hands over repo/branch/worktree, forbids git/GitHub mutation, states scope rules, names the harness's test command (`testNote`) |
| `planSystemPrompt`       | system prompt for the read-only plan run — same autonomy rules, but forbids edits entirely and defines what a plan must contain |
| `prCommentSystemPrompt`  | system prompt for addressing PR review feedback — same rules as `systemPrompt`, reframed around a branch/PR that already exist |
| `planTaskPrompt`         | task prompt for the plan run — the issue body/comments plus, on a re-plan, the previous plan and the human feedback that followed it |
| `implementTaskPrompt`    | task prompt for the implement run — the issue plus the approved plan comment |
| `prCommentTaskPrompt`    | task prompt for a PR-comment run — the triggering comment(s), thread context, and any review summaries |

`issueContext` (also in `prompt.go`) renders the shared issue-body/comment block all the task
prompts embed, truncating at `maxBodyChars`/`maxCommentChars`/`maxCommentsInclu` so a very long
issue thread can't blow the prompt out. It also drops the harness's own comments (the plan, the
PR announcement, failure notes — anything carrying the `<!-- coding-agent-loop:...` marker) and
bare `implement` approvals before that window is applied: none of it is information the model
needs re-sent to itself on every turn, and on a retry the failure notes are pure noise. Only
genuine human discussion survives the filter. `prCommentTaskPrompt` caps at `maxPRCommentsInclu`,
`maxDiffHunkChars`, and `maxReviewsInclu` for the same reason on the PR-comment path. See issue
#18.

To change what the agent is told, edit the relevant function in `prompt.go` — `prompt_test.go`
pins the exact wording of the harness rules (git/GitHub ownership, scope, autonomy), so a
deliberate change there needs an updated test alongside it, not just an updated prompt.

## How Claude Code is invoked

Every run — plan, implement, or PR-comment — goes through the same headless invocation in
`internal/claude/runner.go` (`Runner.Run`). The prompt is written to the CLI's stdin (so its
length and quoting are never a shell concern); the system prompt is appended via a flag; the
result is parsed from a streamed JSONL transcript:

```sh
claude --print --output-format stream-json --verbose --no-session-persistence \
  --strict-mcp-config --disable-slash-commands \
  --exclude-dynamic-system-prompt-sections --autocompact 120000 \
  --setting-sources project --disallowed-tools Agent \
  --model <head of the role's models.json ladder> \
  --fallback-model <the rest of that ladder, comma-separated> \
  --effort <models.json "effort" for this model+role, if set> \
  --permission-mode <claude.plan_permission_mode | claude.permission_mode; omitted when empty> \
  --max-turns <claude.plan_max_turns | claude.max_turns, omitted when 0> \
  --max-budget-usd <claude.plan_max_budget_usd | claude.max_budget_usd, omitted when 0> \
  --append-system-prompt <one of the prompts above> \
  --add-dir <the worktree>
  # + claude.extra_args, appended verbatim
```

with the task prompt piped in on stdin and `cwd` set to the worktree. `--output-format
stream-json` is what makes each assistant/tool event available to the harness as it happens (used
to renew the run's lease and to capture the session ID as soon as it's announced, before any
result); `--no-session-persistence` keeps one run from leaking state into the next. The model and
its fallbacks come from the priority-ordered `models.json` ladder for that phase's role (`plan` or
`implement` — see [models.json](#modelsjson)); `--effort` is only passed when that model configures
one for the role, otherwise the CLI's own default applies. The terminal `type: "result"` event
(tokens used, cost, which model actually served the run, stop reason) is what gets recorded against
the run in SQLite.

The flags on the second and third lines are unconditional, baked-in defaults with no config knob
(see issue #18): the daemon shells out with the operator's own environment, so without them every
run would inherit that operator's ambient MCP servers, skills, settings and subagents on every
single turn. `--strict-mcp-config` loads zero MCP servers (the harness only needs the built-in
file/bash tools); `--disable-slash-commands` drops the skills listing, which the harness never
invokes anyway; `--exclude-dynamic-system-prompt-sections` moves per-machine sections (cwd, env,
git status) out of the cached system prompt and into the first user message, improving
prompt-cache reuse; `--autocompact 120000` bounds how large the conversation grows before
compaction, which is what caps the per-turn cache-read cost on a long run. `--setting-sources
project` loads only the target repository's own settings and `CLAUDE.md`, not the operator's
user-level `~/.claude` ones, whose `CLAUDE.md`, plugins, hooks and auto-memory would otherwise ride
along on every run. `--disallowed-tools Agent` removes subagents: each one starts cold and re-reads
the repository the main session is already reading, which multiplied the cost of a run several
times over. An operator who needs
MCP in agent runs can still add `--mcp-config <file>` to `claude.extra_args`, which
`--strict-mcp-config` honours.

Plan runs are deliberately **not** run in the CLI's own plan mode (`--permission-mode plan`). Plan
mode layers its own workflow on top of the harness's prompt — fan out into parallel Explore
subagents, then a Plan subagent, then write a plan file and call `ExitPlanMode` — and every one of
those subagents starts cold and re-reads the repository, so a single plan cost several full
explorations. A plan run gets the CLI's full tool set less `Agent`, the same as an implement run;
what it may do without asking is governed by `claude.plan_permission_mode`. `claude.plan_max_turns`
(default 40) caps how long it may explore; `claude.max_turns` (default 80) does the same for
implement and PR-comment runs. `claude.plan_max_budget_usd` and `claude.max_budget_usd` (default 0,
uncapped) do the same by spend. A run that hits a cap fails like any other failed run — failure
comment, back-off, one rung down the ladder — and the failure names the CLI's `error_max_turns`
or `error_max_budget_usd`.

The plan and implement runs split the work so the repository is explored once, not twice. The plan
prompt asks for precise anchors (files, functions, line numbers) for every edit, and an implement run
with an approved plan is told to start from those anchors and read beyond them only where the plan
leaves something out. The implement and PR-comment system prompts also name the test command the
harness runs afterwards (see [Verification](#verification)), so the agent runs at most a narrow test
mid-task rather than the whole suite.

## Responding to PR comments

Once a draft PR is open, a reviewer can hand feedback back to the agent without re-labelling
anything: comment on the PR mentioning the handle in `github.pr_comments.mention` (`@coding-agent`
by default), and the daemon picks it up on its next poll.

1. **Discover** — `gh search prs --author <the daemon's own login>` scoped to `github.owners`, run
   before issue discovery in every tick and drawing from the same per-repo concurrency budget: a
   reviewer waiting on a reply outranks starting a new issue. Only PRs the daemon itself opened, on a
   branch starting with `workspace.branch_prefix`, are ever considered — a hard rule, not a config
   knob, so the daemon only ever pushes to branches it created itself.
2. **Match** — every conversation comment and inline review comment is checked for the mention.
   Quoted lines (`>`) and fenced code blocks don't count, so a comment that merely quotes or shows a
   previous mention can't re-trigger the agent, and the daemon skips its own comments and marker-
   tagged replies. Only commenters whose `author_association` is `OWNER`, `MEMBER`, or `COLLABORATOR`
   (or who appear in `github.pr_comments.allowed_authors`) can trigger a run — review summary bodies
   are shown to the model as context but can never trigger one, since GitHub's REST API has no
   reactions endpoint for a review as a whole.
3. **Acknowledge** — every matching comment gets `github.pr_comments.ack_reaction` (👀 by default)
   immediately, before any cloning: that's the visible promise that it was seen.
4. **Address** — the PR's own branch is checked out as-is (not reset against the default branch), and
   Claude is given the PR and its triggering comments, with the same no-git/no-GitHub-mutation
   contract as the issue flow, reframed around a branch and PR that already exist. If the feedback is
   a question rather than a change request, the agent answers it in its final summary instead of
   editing code — that still counts as addressed.
5. **Deliver** — if there's a code change, it's committed, verified, and pushed to the PR's branch;
   either way a reply is posted summarising what was done, and each comment gets
   `github.pr_comments.done_reaction` (👍 by default).
6. **Retry** — a failed attempt leaves the 👀 in place (the comment was seen) and retries after the
   same exponential back-off as a failed issue, tracked per comment so one stuck comment doesn't hold
   up others on the same PR. A daemon restart between the 👀 and the reply is not stranded: the task
   is recorded as soon as the reaction goes out, and a subsequent pass retries it.

## Configuration reference

### config.json

Copy `config.example.json` and edit. Durations are Go duration strings (`"5m"`, `"45m"`, `"90m"`).
`~` is expanded to your home directory.

This repository's own `config.json` is also **compiled into the binary** at build time — see
[Embedded defaults](#embedded-defaults) for exactly when that copy is used versus an external file.

```json
{
  "github": {
    "label": "agent-ready",
    "working_label": "agent-working",
    "done_label": "agent-done",
    "failed_label": "agent-failed",
    "plan_label": "agent-planned",
    "human_planned_label": "human-planned",
    "owners": ["ableinc"],
    "exclude_repos": [],
    "search_limit": 50,
    "poll_interval": "5m",
    "binary": "gh",
    "pr_comments": {
      "enabled": true,
      "mention": "@coding-agent",
      "search_limit": 30,
      "max_age": "168h",
      "ack_reaction": "eyes",
      "done_reaction": "+1",
      "allowed_authors": [],
      "allowed_associations": ["OWNER", "MEMBER", "COLLABORATOR"]
    }
  },
  "workspace": {
    "root": "~/.agent-loop/work",
    "repos_root": "~/.agent-loop/repos",
    "logs_root": "~/.agent-loop/logs",
    "keep_failed": true,
    "branch_prefix": "agent/issue-"
  },
  "run": {
    "max_concurrent_repos": 3,
    "timeout": "45m",
    "lease": "90m",
    "verify_timeout": "10m",
    "retry_backoff": "15m",
    "retry_backoff_max": "24h"
  },
  "claude": {
    "binary": "claude",
    "permission_mode": "bypassPermissions",
    "plan_permission_mode": "",
    "max_turns": 80,
    "plan_max_turns": 40,
    "max_budget_usd": 0,
    "plan_max_budget_usd": 0,
    "extra_args": [],
    "usage_poll_interval": "15m",
    "usage_backoff": "15m",
    "credentials_path": "~/.claude/.credentials.json",
    "usage_cache_path": "~/.agent-loop/usage-cache.json"
  },
  "verify": {
    "auto_detect": true,
    "commands": {},
    "env": { "PATH": "/usr/local/go/bin:/usr/local/bin:/usr/bin:/bin" }
  },
  "server": {
    "addr": "127.0.0.1:8787",
    "ui": true,
    "password": ""
  },
  "store": {
    "path": "~/.agent-loop/state.db"
  },
  "discord": {
    "enabled": false,
    "webhook_url": ""
  },
  "git": {
    "author_name": "coding-agent-loop[bot]",
    "author_email": "coding-agent-loop@users.noreply.github.com"
  },
  "models_path": "models.json"
}
```

| Field                                                  | Meaning                                                                                                                            |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `github.label`                                         | trigger label; **must not be empty**, or every open issue would match                                                              |
| `github.working_label` / `done_label` / `failed_label` | status labels the daemon swaps `label` for                                                                                         |
| `github.plan_label`                                    | label added while a posted plan awaits an `implement` reply, removed once the change is delivered                                  |
| `github.human_planned_label`                           | when present alongside `label`, the issue body is adopted as the plan verbatim instead of running Claude to draft one              |
| `github.owners`                                        | users/orgs to search; **required, must list at least one non-blank entry** — the daemon refuses to start otherwise, so it can never fall back to scanning every repo the `gh` token can see |
| `github.exclude_repos`                                 | `owner/name` repos to never touch, even if labelled                                                                                |
| `github.search_limit`                                  | max issues fetched per discovery pass                                                                                              |
| `github.poll_interval`                                 | how often discovery runs                                                                                                           |
| `github.pr_comments.enabled`                           | watch the daemon's own open PRs for `@`-mentions and act on them (see [Responding to PR comments](#responding-to-pr-comments))     |
| `github.pr_comments.mention`                            | handle a comment must contain to trigger a response; **must start with `@`**                                                       |
| `github.pr_comments.search_limit`                      | max of the daemon's own open PRs checked per pass                                                                                  |
| `github.pr_comments.max_age`                           | ignore comments older than this; `0` disables the limit                                                                            |
| `github.pr_comments.ack_reaction` / `done_reaction`    | GitHub reaction content applied on pickup / once addressed; one of `+1 -1 laugh confused heart hooray rocket eyes`                 |
| `github.pr_comments.allowed_authors`                   | explicit login allowlist for who may trigger the agent; empty falls back to `allowed_associations`                                 |
| `github.pr_comments.allowed_associations`               | `author_association` values permitted to trigger the agent (`OWNER`, `MEMBER`, `COLLABORATOR`, ...) when `allowed_authors` is empty |
| `workspace.root`                                       | where per-issue worktrees live                                                                                                     |
| `workspace.repos_root`                                 | where the one-per-repo checkout-less clones live                                                                                   |
| `workspace.logs_root`                                  | where JSONL run transcripts are written                                                                                            |
| `workspace.keep_failed`                                | keep a failed run's worktree on disk for inspection instead of deleting it                                                         |
| `run.max_concurrent_repos`                             | how many repos can have work in flight simultaneously                                                                              |
| `run.retry_backoff`                                    | wait before a failed issue may be claimed again; doubles with each consecutive failure                                             |
| `run.retry_backoff_max`                                | cap on that doubling; must be `>= run.retry_backoff`                                                                               |
| `run.timeout`                                          | wall-clock limit for one Claude invocation                                                                                         |
| `run.lease`                                            | how long a claim is held before it's considered abandoned; **must exceed `run.timeout`**, or a still-running claim could be stolen |
| `run.verify_timeout`                                   | wall-clock limit for the test command                                                                                              |
| `claude.binary`                                        | executable name/path for the Claude Code CLI                                                                                       |
| `claude.permission_mode`                               | passed through as `--permission-mode` for the implement run                                                                        |
| `claude.plan_permission_mode`                          | passed through as `--permission-mode` for the planning run; default empty (no flag, the CLI's own default) — don't use `plan`, which spawns subagents (see [How Claude Code is invoked](#how-claude-code-is-invoked)) |
| `claude.max_turns`                                     | `--max-turns` for implement and PR-comment runs; default `80`, `0` means no cap                                                    |
| `claude.plan_max_turns`                                | `--max-turns` for planning runs; default `40`, `0` means no cap                                                                    |
| `claude.max_budget_usd`                                | `--max-budget-usd` for implement and PR-comment runs; `0` (the default) means no cap                                               |
| `claude.plan_max_budget_usd`                           | `--max-budget-usd` for planning runs; `0` (the default) means no cap                                                               |
| `claude.usage_poll_interval` / `usage_backoff`         | advisory OAuth usage poll cadence and 429 backoff; **must be ≥ 1m**                                                                |
| `claude.credentials_path`                              | where the CLI's OAuth token lives, read for the advisory usage snapshot                                                            |
| `verify.auto_detect`                                   | try `Makefile` → `go.mod` → `package.json` → `Cargo.toml` → `pyproject.toml`, in that order                                        |
| `verify.commands`                                      | per-repo override, keyed `"owner/name": "shell command"`                                                                           |
| `verify.env`                                           | extra environment for the test command — mainly `PATH`, so the daemon can find language toolchains (see [Verification](#verification)) |
| `server.addr`                                          | control API bind address; keep loopback-only                                                                                       |
| `server.ui`                                            | mount the web interface at `/ui` (and redirect `/` to it); see [Web interface](#web-interface)                                     |
| `server.password`                                      | optional password for the web console and control API; empty disables authentication; stored in plaintext, so keep `config.json` readable only by the daemon user |
| `store.path`                                           | SQLite database path                                                                                                               |
| `discord.enabled`                                      | turn on Discord status notifications (see [Discord notifications](#discord-notifications))                                         |
| `discord.webhook_url`                                  | the channel's incoming webhook URL; **required** if `discord.enabled` is true                                                      |
| `git.author_name`                                      | commit author name for work the loop produces; distinct from your own so agent commits are easy to spot; empty falls back to `coding-agent-loop[bot]` |
| `git.author_email`                                     | commit author email to go with `git.author_name`; empty falls back to `coding-agent-loop@users.noreply.github.com`                |
| `models_path`                                          | where to look for `models.json`; see [Embedded defaults](#embedded-defaults) for how the default value is resolved                 |

### Migrating config.json

`config.Load` parses with `DisallowUnknownFields`, so a `config.json` left over from an older
release — missing a field the schema has since gained, or still carrying one it has since dropped
— fails to load outright rather than starting with a guessed default. `--migrate-config` fixes
that in place: it keeps every value the file already sets, adds any field the schema has gained
since at its default, and drops (while reporting) any field the schema no longer has.

```sh
make migrate-config                              # migrates config.json
CONFIG=/etc/coding-agent-loop/config.json make migrate-config
bin/coding-agent-loop --config config.json --migrate-config              # same thing, directly
bin/coding-agent-loop --config config.json --migrate-config --dry-run    # preview on stdout, write nothing
```

The original is saved alongside it as `config.json.bak` before anything is written. Paths (`~/...`)
are left exactly as written — migrating never bakes an expanded, host-specific path into the file.

### models.json

The ladder the loop climbs down when a model is rate-limited or fails. No model identifier is
hardcoded in Go — this file is the only place to update one.

```json
{
  "models": [
    {
      "id": "claude-opus-5-5",
      "alias": "claude-opus-5-5",
      "roles": ["plan"],
      "priority": 1,
      "effort": { "plan": "medium" }
    },
    {
      "id": "claude-sonnet-5-5",
      "alias": "claude-sonnet-5-5",
      "roles": ["plan", "implement"],
      "priority": 2,
      "effort": { "plan": "medium", "implement": "medium" }
    }
  ]
}
```

- `id` is the canonical model identifier, recorded in the `runs` table so history stays meaningful
  even if an alias's meaning shifts later.
- `alias` is what's passed on the CLI.
- `roles` — `plan` (writes the plan comment) and `implement` (does the work) each have their own
  ladder, selected independently per phase; a registry needs at least one model serving each or the
  loop refuses to start. These are the only two roles: the loop never spends a model call on
  anything but planning and implementing — GitHub reads/writes (issues, comments, PRs) go straight
  through the GitHub API, not through Claude.
  **Give every role at least two rungs.** A single-model ladder passes no `--fallback-model`, so a
  momentarily overloaded model fails the run outright instead of falling through to the next one,
  and the 30-minute cooldown has nowhere to send the retry.
- `priority` — lower runs first within a role. The head of the priority-ordered list for a role
  becomes `--model`; the rest become `--fallback-model a,b,...`.
- `effort` (optional) — maps a role this model serves to the CLI's `--effort` value:
  `low`, `medium`, `high`, `xhigh`, or `max`. A role missing from the map runs without `--effort`,
  i.e. the CLI's own default. A model can carry a different effort per role, since planning
  (worth spending more reasoning on) and implementing the already-approved plan (more mechanical)
  have different quality/cost tradeoffs.
- A model that fails or hits a limit is put on a 30-minute cooldown, so the next attempt starts
  lower on the ladder. Retries also start one rung lower for every failure recorded on the issue,
  wrapping back to the head once the ladder has been walked, since retries are unbounded — a
  successful plan run does not demote the implement run that follows it, since it isn't a failure.
  If every candidate is cooled down, the full ladder is used anyway — refusing to run at all is
  worse; the usage gate is the real brake.

This repository's own `models.json` is **compiled into the binary** at build time via `go:embed`
(see [Embedded defaults](#embedded-defaults)), so a `coding-agent-loop` binary copied to a host on
its own — no repo checkout, no `models.json` alongside it — still boots with a working ladder.
When `models_path` is left at its default (`"models.json"`), a `models.json` found **next to the
running binary** always takes precedence over the embedded copy, so you can still customize the
ladder on a given host without rebuilding. Point `models_path` at a different location and that
exact file is required to exist — there's no silent fallback for an explicit path.

## Embedded defaults

This repository's own `config.json` and `models.json` — whatever they contain at build time — are
compiled into the binary via `go:embed` (a small root-level package, `embedded.go`, since `go:embed`
can't reach outside the directory of the file declaring it, and both files live at the repo root).
**Building the binary fails outright if either file is missing from the repo root** — there's no way
to make the embed conditional — so `make build` checks for both up front and refuses to proceed
otherwise (see `build-check` in the Makefile).

At startup, each file is looked up independently, in this order:

1. **`--config <path>`**, if you pass it: that exact file is used and must exist — no fallback.
2. Otherwise, **`config.json` next to the running binary itself** (its own directory, not your shell's
   current directory) — used if present.
3. Otherwise, the **embedded copy** compiled in at build time.

`models.json` follows the same rule via `models_path` inside whichever config.json won: leaving it
at the default `"models.json"` means "look next to the binary, then fall back to the embedded copy";
pointing it at anything else is treated as an explicit path, which must exist.

This means a binary built from this repository as-is ships with **this repository's own settings as
its fallback** — including `github.owners`, and `discord.webhook_url` if Discord is enabled — for
anyone who runs it without supplying their own `config.json`. If you're building this for your own
use, put your real settings in `config.json` before running `make build`, or always pass `--config`
pointing at your own file.

The systemd unit `--install` writes (see [Deploying with systemd](#deploying-with-systemd)) always
passes an explicit `--config /opt/coding-agent-loop/config.json`, which is step 1 above — so under
systemd, step 2 never applies. `--install` itself is what guarantees that file exists: it writes
either your `--config` file's content there, or — if you ran `--install` without `--config` — the
embedded config's content, so the installed service still boots on the embedded defaults rather than
failing to find an explicit path that was never created.

## When it stops

The loop runs around the clock and stops for exactly two reasons:

1. **A usage limit.** When the Claude CLI reports one, the gate closes until the reset time it
   gave, or a 5m → 15m → 30m → 60m backoff when it gave none. In-flight runs finish; only new
   claims are blocked.
2. **You paused it** — `curl -XPOST localhost:8787/pause`.

The OAuth usage endpoint is also polled (throttled, with 429 backoff) but is **advisory only**: it
populates `/status` and never closes the gate, because it rate-limits hard and its payload is not
contractual.

## Control API

Loopback-only by default. It can pause and cancel work, so do not expose it.

| Route                        | Purpose                                                             |
| ---------------------------- | ------------------------------------------------------------------- |
| `GET /healthz`               | liveness                                                            |
| `GET /auth`                  | whether `server.password` is set, and whether the caller's credential is currently valid |
| `POST /login`                | exchange the configured password for a session token                |
| `POST /logout`               | revoke the presented session token                                  |
| `GET /status`                | gate state, in-flight runs, claims, model cooldowns, usage snapshot |
| `GET /runs?limit=&repo=`     | recent runs with outcome, model, cost, PR link, created/started/ended timestamps; `kind` distinguishes an issue run from a PR-comment run |
| `GET /runs/{id}`             | one run plus its event timeline                                     |
| `GET /runs/{id}/log`         | the raw JSONL transcript of the Claude run                          |
| `GET /sessions?repo=&issue=&limit=` | Claude session IDs recorded per repo/issue, newest first     |
| `GET /config`                | current configuration, with the Discord webhook URL and web console password redacted |
| `GET /models`                | the model registry plus the plan/implement ladders and which models are cooled down |
| `POST /pause` `POST /resume` | stop / resume claiming new work                                     |
| `POST /gates/clear`          | reopen one active gate now; body `{"kind": "usage_limit"}` (any kind from `/status`, including `model:<id>` cooldowns) |
| `POST /runs/{id}/cancel`     | cancel an in-flight run                                             |
| `POST /poll`                 | run a discovery pass now, instead of waiting for `github.poll_interval` |
| `GET /`                      | redirects to `/ui/` when `server.ui` is enabled                     |
| `GET /ui/`                   | the web interface (see [Web interface](#web-interface))            |

Mutating routes (`POST`) reject a request whose `Origin` or `Referer` header names a non-loopback
host, so a page loaded from another site cannot drive this API from a visitor's browser. A request
with neither header — `curl`, scripts, anything hitting the API directly — is unaffected; that
remains the documented way to use it.

When `server.password` is set, every route requires a credential **except** `GET /healthz`,
`GET /auth`, `POST /login`, `GET /`, and everything under `GET /ui/*` (those must stay open for the
lock screen itself to load). Send it as `Authorization: Bearer <value>`, where `<value>` is either
the configured password itself or a token obtained from `POST /login` — both are accepted, so
existing scripts keep working unchanged:

```sh
curl -H "Authorization: Bearer $PASSWORD" localhost:8787/status
```

## Web interface

A small browser console for the control API above, compiled into the binary via `go:embed` (see
`internal/web`) — no separate install, no network access at runtime, no build tooling required.
Open `http://127.0.0.1:8787/` (redirects to `/ui/`) once the daemon is running.

It has five views: a **dashboard** (gate state with a Clear button per gate, active claims, in-flight runs with a Cancel button,
pause/resume, and a "Run discovery now" button), **runs** (filterable history with cost, tokens,
verification outcome, and PR links), a **run detail** page (full metrics, event timeline, and a
lazily-loaded transcript viewer — the transcript is not fetched until you ask for it, since it can
run to megabytes), **sessions** (Claude session IDs per repo/issue, with copy-to-clipboard), and a
read-only **config** view (current settings and the model ladders, with cooled-down models struck
through). It polls `/status` every few seconds (configurable, pauses automatically when the tab is
hidden) rather than holding a persistent connection.

It shares the same posture as the rest of the control API: **loopback-first, and unauthenticated by
default.** Anything with local access to the port has full control, same as `curl`. Set
`"server": {"ui": false}` to disable the mount entirely and keep only the JSON API.

Setting `server.password` puts a lock screen in front of the console. Unlocking stores a session
token in the browser's `sessionStorage`, not a cookie and not `localStorage`, so closing the tab or
browser logs you out; a daemon restart invalidates every outstanding session too, since tokens are
only ever kept in memory. The password is not a substitute for binding to loopback — there is no
TLS here, so a password sent over a non-loopback connection is sent in the clear.

## Discord notifications

Optional, **one-way** status updates posted to a Discord channel (e.g. `#coding-agent-loop`) via an
incoming webhook. The daemon only ever POSTs to it — it never reads the channel, never listens for
messages, and never takes requests from it. There is nothing to secure against on the receiving
end because a webhook URL is push-only by construction.

To enable it:

1. In Discord: channel settings → Integrations → Webhooks → New Webhook, then copy its URL.
2. In `config.json`:

   ```json
   "discord": {
     "enabled": true,
     "webhook_url": "https://discord.com/api/webhooks/..."
   }
   ```

Once enabled, every one of these posts an embed. Every run notification's title links straight to
the GitHub issue, and carries an `Issue` field with the same link, the run ID, and attempt number —
one click reaches the issue from any message, even ones (like a failure or a cancellation) that
would otherwise show only its plain-text `owner/name#42`:

- **Run claimed** — plus how many earlier attempts on that issue failed, when it is a retry.
- **Claude finished** — model, session ID, turns, cost, tokens in/out, wall-clock duration.
- **Verification** — passed, failed, or skipped, with the command and, on failure, the tail of the
  test output, so the channel says what broke without opening the PR.
- **Draft PR opened** — title links the PR (with the issue link kept in the `Issue` field), model,
  session ID, cost, verification status, total run duration, diffstat.
- **Run failed** — the cause and **when the next attempt is due** (retries are unbounded, so "when"
  is the useful number).
- **Run abandoned** — a run that was skipped rather than attempted: the issue closed, lost its
  label, or is already covered by a PR.
- **Run deferred** — a run the usage gate stopped. Neither an attempt nor a failure.
- **Run cancelled** — `POST /runs/{id}/cancel`, linking the issue when the run's repo/issue could
  be looked up.
- **Label update failed** — the labels on GitHub now disagree with the store, and which edit was
  refused. Otherwise invisible.
- **Model cooled down** — which model, until when, and why, so a run served from lower on the ladder
  than expected is explainable.
- **Usage gate** — closes (with reason and until-when) and clears.
- **Pause / resume** — whenever `POST /pause` or `POST /resume` is called.
- **Daemon start / stop** — startup states the trigger label, owners, poll interval, concurrency,
  retry back-off, and whether it is a dry run, plus every model `models.json` defines (with its
  priority and roles), which file it was loaded from — one next to the binary, or the copy
  embedded in it — and the priority-ordered plan and implement ladders with each rung's effort;
  shutdown says graceful or crash. (Skipped for
  `--once` passes, which aren't really "the daemon.")

A Discord outage, timeout, or rate-limit is logged and dropped — it never blocks, delays, or fails
an actual run. Leave `discord.enabled` false (the default) to disable it entirely; no network calls
are made when it's off.

## Safety boundaries

Claude runs with `--permission-mode bypassPermissions`, so within a run it can do anything your
user can. What constrains it:

- **The label** is per-issue opt-in; **`exclude_repos`** is the per-repo veto.
- **`github.owners` is a hard allowlist, not a search hint.** It's required at startup (an empty or
  all-blank list fails config validation), and every repo the daemon is about to act on is checked
  against it independently in three places — the `gh` client's own post-filter on search results,
  the top of the discovery loop, and the eligibility check right before a claim — so a `gh` bug or
  regression can't quietly widen scope to repos the daemon doesn't own.
- **The remote is re-checked immediately before every push** — a worktree whose `origin` is not the
  repository the run claimed is refused.
- **The harness owns git and GitHub.** The system prompt forbids the agent from pushing, opening
  PRs, commenting, or rewriting history; the daemon does all of it.
- **Nothing is ever merged**, and every PR is a draft.
- Child processes run in their own process group and are killed as a group on timeout, so a
  runaway grandchild (a stray build/test process) can't outlive the run.
- **PR comments only ever act on PRs the daemon itself opened, on a branch under
  `workspace.branch_prefix`.** A mention on any other pull request is ignored outright.
- **Only permitted commenters can trigger a run from a PR comment** — `author_association` in
  `OWNER`/`MEMBER`/`COLLABORATOR`, or an explicit `github.pr_comments.allowed_authors` entry —
  otherwise an arbitrary commenter on a public repo could drive a `bypassPermissions` Claude run.
- `--dry-run` suppresses PR-comment reactions and replies exactly like it does labels, comments, and
  pushes on the issue path.

`--install` below scopes the systemd unit's filesystem access to `/opt/coding-agent-loop` and its
own `~/.agent-loop` regardless of which account it runs as (see
[Deploying with systemd](#deploying-with-systemd) for why that's normally your own account, not a
separate one).

## Deploying with systemd

The unit is a template embedded in the binary — `internal/install/coding-agent-loop.service` is its
only source, compiled in via `go:embed`. `--install` renders it against whichever account will
actually run the service, then writes, enables, and starts it.

```sh
sudo bin/coding-agent-loop --install --config config.json
```

**Run this via `sudo` from your own already-authenticated account** (the one with `gh auth login`
and Claude Code already logged in) — not as a `root` login shell. `--install` reads `$SUDO_USER`,
which `sudo` sets to the account that invoked it, and runs the service as _that_ account. This
matters because gh and Claude Code store their auth per-user (`~/.config/gh`,
`~/.claude/.credentials.json`); a service running as anyone else has no credentials to use, which
surfaces as `claude binary "claude" is not on PATH` or `gh is not authenticated` in the journal even
when both work fine interactively.

`--install` (root required):

1. resolves the target account from `$SUDO_USER` (falling back to creating an isolated
   `coding-agent-loop` system user only if there is no `$SUDO_USER` — e.g. already logged in as
   root — in which case you must separately run `sudo -u coding-agent-loop gh auth login` and the
   Claude Code login flow before the service can do anything);
2. copies the running binary to `/opt/coding-agent-loop/bin/coding-agent-loop`;
3. writes `/opt/coding-agent-loop/config.json` — **never** overwriting one already there. Its content
   is `--config`'s file if you passed one, otherwise the config embedded in the binary at build time
   (see [Embedded defaults](#embedded-defaults)): the systemd unit's `ExecStart` always names this
   exact path explicitly, so it must exist for the service to start regardless of whether you passed
   `--config`;
4. writes `/etc/systemd/system/coding-agent-loop.service` with `User=`/`Group=` set to that account;
5. runs `systemctl daemon-reload` then `enable --now coding-agent-loop.service`;
6. confirms the unit reached `active`.

Re-running it is safe: it replaces the binary but leaves an existing config untouched.

```sh
bin/coding-agent-loop --print-service   # print the unit --install would write, e.g. run as yourself
```

`--print-service` needs no privileges; it renders the unit for whichever account would be resolved
right now (also honoring `$SUDO_USER` if set) and writes it to stdout, so you can check who it would
run as before committing to `--install`.

The unit itself: `Type=simple`, restarts on failure, `KillSignal=SIGTERM` with
`TimeoutStopSec=50m` (longer than one run timeout, so a SIGTERM drains in-flight work instead of
killing it mid-push), and hardened with `ProtectSystem=strict`, `ProtectHome=read-only`,
`NoNewPrivileges=true`, and `ReadWritePaths` scoped to `/opt/coding-agent-loop` and the service
account's own `~/.agent-loop` and `~/.claude`. `~/.claude` has to stay writable because Claude
Code's OAuth access token is short-lived and the CLI refreshes it transparently, rewriting
`~/.claude/.credentials.json` on use — under a read-only home the CLI can read the token but never
persist the refreshed one, so it keeps reusing the same token until it hard-expires and every run
starts failing with `OAuth access token has expired`.

Common operations once installed:

```sh
sudo systemctl status coding-agent-loop      # is it running
journalctl -u coding-agent-loop -f           # tail logs
sudo systemctl stop coding-agent-loop        # drains in-flight work, then stops (or: make stop-service)
sudo systemctl start coding-agent-loop       # (or: make start-service)
sudo systemctl restart coding-agent-loop
curl localhost:8787/status            # gate/run state (from the host, not the service user)
```

To remove the service `--install` created, leaving all data in place:

```sh
sudo bin/coding-agent-loop --uninstall   # or: make uninstall
```

To remove the service *and* its data:

```sh
sudo bin/coding-agent-loop --uninstall --purge   # or: make purge
```

`--uninstall` (root required) always does this much:

1. stops and disables `coding-agent-loop.service` (fine if it wasn't running);
2. removes `/etc/systemd/system/coding-agent-loop.service` and runs `systemctl daemon-reload`;
3. removes `/opt/coding-agent-loop` entirely (binary and config).

Only with `--purge` does it also:

4. read `workspace.root`, `workspace.repos_root`, `workspace.logs_root`, `store.path`, and
   `claude.usage_cache_path` from `/opt/coding-agent-loop/config.json` (the copy that actually drove
   the running service — falling back to whatever `--config` points at, default `config.json`, if
   that copy is already gone, then to the compiled defaults under `~/.agent-loop` if neither is
   found) and remove exactly those directories/files, resolved against the account the service ran
   as — **not** `claude.credentials_path`, which is Claude Code's own login and predates this app's
   install;
5. if `--install` ever fell back to creating the dedicated `coding-agent-loop` system user (no
   `$SUDO_USER` at install time), remove that account and its entire home (`userdel -r`) — safe
   because that account and home exist solely for this service, and a superset of step 4 for
   anything under it.

Without `--purge`, the configured state paths and (if applicable) the dedicated account/home are
left untouched, and `--uninstall` logs each path it left behind.

If you moved `workspace.root`/`workspace.repos_root`/`workspace.logs_root`/`store.path`/
`claude.usage_cache_path` to non-default locations, step 4 follows your config there too — it does
not assume `~/.agent-loop`. Run `--uninstall` the same way you ran `--install` (`sudo` from your own
account, or with the same `--config`) so it resolves the same account and config `--install` used.

## Layout

| Path                    | Role                                                                          |
| ----------------------- | ------------------------------------------------------------------------------ |
| `embedded.go`            | `go:embed` for the repo-root `config.json`/`models.json` (see [Embedded defaults](#embedded-defaults)) |
| `cmd/agent.go`          | flags, boot checks, wiring, resolving config/models paths                    |
| `internal/config`       | configuration load and validation                                            |
| `internal/models`       | models.json parsing, ladder selection                                        |
| `internal/store`        | SQLite: claims, runs, gates, events, sessions                                |
| `internal/gh`           | GitHub CLI wrapper                                                            |
| `internal/git`          | clones and worktrees                                                         |
| `internal/claude`       | headless Claude runs, stream-json parsing                                    |
| `internal/gate`         | usage-limit detection and pausing                                            |
| `internal/verify`       | detect and run the repo's tests                                              |
| `internal/orchestrator` | the loop, prompts, PR reports                                                |
| `internal/server`       | Fiber v3 control API                                                         |
| `internal/web`          | the browser console (`go:embed`), served by `internal/server` at `/ui`      |
| `internal/proc`         | process-group isolation                                                      |
| `internal/install`      | embedded systemd unit, `--install`/`--uninstall`                             |

## Tests

```sh
make test    # go test -race ./...
```

External binaries are stubbed with shell scripts on disk, so the whole pipeline is exercised
without network access or subscription usage.

## Troubleshooting

| Symptom                                                                           | Likely cause                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `start-up checks failed: gh is not authenticated`                                 | run `gh auth login` with `repo` + `read:org` scopes                                                                                                                                                                                                                                                                                                                                                                            |
| `github.owners must list at least one owner: ...`                                 | `config.json`'s `github.owners` is missing, empty, or all-blank; list at least one user/org                                                                                                                                                                                                                                                                                                                                    |
| `coding-agent-loop: refusing to build, missing: config.json models.json`          | `make build` (or any target that depends on it) found `config.json` and/or `models.json` missing next to the Makefile; run `make config` and make sure both files exist, or pass `CONFIG=`/`MODELS=` to point elsewhere                                                                                                                                                                                                      |
| `discovery returned a repo outside github.owners; refusing to touch it`           | a `gh search issues` result named a repo not owned by any entry in `github.owners`; the daemon skips it and logs this rather than acting on it — investigate why `gh` returned it (stale index, `--owner` flag behavior) if it recurs                                                                                                                                                                                        |
| Nothing ever gets picked up                                                       | confirm an issue actually carries the exact `github.label` value and is open, and its repo isn't in `exclude_repos`                                                                                                                                                                                                                                                                                                            |
| `/status` shows `claiming_work: false`                                            | check `gates` in the response — either a usage limit is active (wait for `blocked_until`) or someone called `POST /pause`                                                                                                                                                                                                                                                                                                      |
| A PR opened but tests show as failed                                              | expected behavior, not a bug — verification failures are reported in the draft PR body rather than blocking it                                                                                                                                                                                                                                                                                                                 |
| `--install` fails with a permissions error                                        | it must run as root (`sudo`); it writes to `/etc/systemd/system` and `/opt`                                                                                                                                                                                                                                                                                                                                                    |
| Service won't start after `--install`                                             | `journalctl -u coding-agent-loop -e`; most often a missing/invalid `/opt/coding-agent-loop/config.json`                                                                                                                                                                                                                                                                                                                        |
| `git clone` fails with `could not read Username ... terminal prompts disabled`    | gh's git credential helper is normally found by name on `$PATH`, and a systemd service's `$PATH` is minimal — this should no longer happen since the daemon resolves `github.binary` to an absolute path and forces git to use it directly as the credential helper (`internal/git/workspace.go`); if you still see it, confirm `gh auth status` succeeds as the account the service runs as (`sudo -u <user> gh auth status`) |
