---
name: codebase-health
description: Use when running the scheduled codebase health pass in one of my personal project repos, or when asked to look for process improvements there (checks or lint to add, recurring disruptions, agent doc gaps, refactor signals), not bugs.
---

# Codebase health pass

Look at how a project gets built, not at what it does. Each pass reads the repo's recent
history, finds the processes that keep costing time, and files the few improvements worth making
into the project's task queue, where the Steward value-tests them like any other item. A pass
writes no code and opens no PR.

Bugs are out of scope. A bug found along the way is filed only as evidence for a process gap,
such as a missing check that would have caught it, never as its own item.

## Where and when it runs

**Personal projects only.** Run only in a repository whose `origin` owner is `jclaw-labs`,
excluding `jclaw-labs/local-config`, which defines this process, and any fork, template or
archived repo. Stop with one line naming the repo in every other case, including Substack or any
other work repository, even when someone asks.

**One fresh Fable session per repo, weekly.** The pass is a Claude cloud scheduled task, one per
project repo, never a GitHub Actions job: hosted Actions minutes cost money, and every Actions run
on these repos is a cost Jackson pays. Set it up once per repo, from claude.ai's scheduled tasks
page or with `/schedule` inside the repo:

- **Repositories:** the project repo first, then `jclaw-labs/local-config`, so the pass can file
  toolkit findings there (step 5). A cloud session can only reach the repositories its task names.
- **Model:** Fable, at its default effort. If the model selector doesn't offer Fable for
  scheduled tasks, pick the strongest model it does offer; the run report names which one ran.
- **Environment:** the Default cloud environment.
- **Schedule:** weekly, on a different weekday per repo so passes don't stack up in one day.
- **Connectors:** none. The pass needs only `gh` and the clone.
- **Prompt:** `Load the codebase-health skill and run one health pass on this repository. End
  with the run report.`

A pass in a Claude project thread, or one Jackson starts by hand, runs the same steps.

**Skip quiet weeks.** Fable is the expensive tier, so a pass checks first whether there is
anything new to read (step 2) and ends cheaply when there isn't.

## Ordered workflow

### 1. Confirm the repo

Check the scope rule above with `git remote get-url origin` and
`gh api repos/{owner}/{repo} --jq '{fork, archived, is_template}'`.

### 2. Decide the window, or skip

The window is the last 7 days of the default branch, matching the weekly schedule. Nothing is
stored between passes: the window is what makes a pass new, and the repo's
`codebase-health` issues are its memory of what was already filed (step 5).

End the pass with a one-line report when the window holds fewer than 5 commits to the default
branch and no new `Main checks are failing` issue. Don't spend a Fable pass on a quiet week.

### 3. Gather the evidence

Collect inputs with git and REST only; GraphQL may be refused.

- **Commits** in the window, with their changed files: `git log --stat`. Note reverts, `fix`
  commits that follow a recent change to the same lines, and files changed again and again.
- **Merged and closed PRs** in the window, with their review comments and review markers
  (`repos/{o}/{r}/pulls?state=closed&sort=updated&direction=desc`, then each PR's
  `/comments`, `/reviews` and issue comments). Count review rounds, must-address findings by
  kind, and fixes pushed after review.
- **Issues** opened, reopened or closed in the window, especially `Main checks are failing`,
  queue items returned to `Ready`, PRs closed unmerged, and `Needs a person:` holds.
- **Touches collisions** in a task-queue repo: the open items' Touches and the queue's
  eligibility reasons from `task-queue snapshot` (the `touches code held by #N` reasons), plus
  per-file change counts from the window's commits.
- **The existing guardrails:** `scripts/check-main.sh`, the package scripts and lint configs,
  git hooks, `.claude/settings.json` hooks, `AGENTS.md`, `CLAUDE.md` and `REVIEW.md`.

A finding needs a trigger inside the window. Once one shows up, look back up to 90 days for
earlier instances of the same pattern to count it. An idea dropped last week comes back only when
new evidence lands in a later window, which is exactly when it deserves another look.

Read what the cited commits and PRs changed. A pattern guessed from titles is not evidence.

### 4. Look for improvements, in this order

**1. Deterministic checks to add.** This is the priority. Look for a class of mistake that keeps
reaching review or main and that a machine could catch: a lint rule, a type setting, a test, a
script assertion, a hook. Typical sources are review findings of the same kind on two or more
PRs, fix commits for the same kind of slip, and agent instructions that a check could enforce
instead of asking nicely. A rule an agent keeps forgetting is a check waiting to be written.

Prove the check before filing it. Run the candidate rule or script against the current tree and
record its hit count, and show it would have caught at least two of the past instances, by
running it on those commits where practical. A check that fires on hundreds of existing lines
needs a plan for them: a ratchet (below), an autofix, or a narrower rule.

Say where the check runs. Good homes cost nothing per run: `scripts/check-main.sh` (it runs on
Jackson's self-hosted Mac runner, not hosted minutes), a pre-commit or pre-push hook, the test
suite agents already run, or a Claude hook. Never propose a hosted GitHub Actions job.

**2. Recurring disruptions.** Look for what costs the most time, repeatedly: the same area fixed
three times, reverts, PRs that needed three or more review rounds for the same kind of finding,
flaky or slow tests, `Main checks are failing` issues with one cause, merge conflicts on the same
files from parallel work, and queue items that bounced. Name the process change that would stop
it, preferring a deterministic one.

**3. Agent documentation.** File a doc change only where a check can't do the job. Signs: review
findings that cite a rule nobody wrote down, agents repeatedly taking a wrong path the docs could
point away from, and docs that name files, commands or scripts that no longer exist. That last
one is often checkable too, so prefer a check that keeps docs honest over a one-off edit.

**4. Design and structure drift.** Agents copy whatever pattern sits nearest, so a one-off spreads
until something stops it. A structural finding's trigger is a change in the window that added to
the problem, and the fix is a check wherever one can hold the line, with a refactor issue for the
existing cases. Look for:

- **A missing or leaky design system** (repos with a UI): raw colors, spacing, font sizes or
  z-indexes where a token exists; near-duplicate components; one-off styles that later PRs copy;
  review findings about visual consistency. Checks: a token lint such as stylelint rules against
  raw values, a lint banning direct use of primitives a shared component wraps, and a short
  "use these components" index in the agent docs if there is none.
- **Option sprawl:** components or functions that keep gaining variants, boolean flags, optional
  parameters or `if`/`switch` branches on a mode, especially when a PR in the window added another.
  Cite the count of props, parameters or branches and its growth. Checks: complexity and
  parameter-count limits, or a ratchet on them. Refactor: split into separate components or
  functions, or composition, instead of one more flag.
- **Blurred layer boundaries:** API handlers holding business rules or queries, UI code calling
  the data layer or third-party APIs directly, the same validation or mapping repeated per layer,
  and imports that run the wrong way. Checks: import boundary rules (dependency-cruiser, eslint
  `no-restricted-imports` or boundaries plugins, or a small script) that encode which layer may
  call which.
- **Reinvented helpers:** new code that duplicates an existing utility, hook, query or component
  instead of reusing it, and copies that are later fixed in only one place. Industry data shows
  copy-paste rising and refactoring falling as AI writes more code. Checks: a duplicate-code
  detector such as jscpd with a ratchet; doc pointers to the shared helpers.
- **Files that serialize parallel work** (task-queue repos): the queue locks whole files, so a
  file that many changes pass through makes unrelated items wait for each other. Rank files by
  commits in the window and by how many open items list them in Touches, and count Ready items
  that can't start only because of a collision. Simulate the gain: count how many Ready items
  could start if a file stopped colliding, and file a split only when it frees at least one item
  or the file sits in the Touches of three or more open items. Typical fixes: a shared registry
  or list becomes one file per entry, a large type becomes extension files by area, and a long
  doc becomes topic files. Each split only moves code, ends with the Steward updating open
  items' Touches, and is filed as its own refactor issue per file so the splits can run in
  parallel.
- **Hard-to-find code:** inconsistent file layout or naming, default exports, and one concept
  spread across differently named files, so agents can't grep or glob their way to the existing
  version and write a new one.

**5. Bypassed and weak guardrails.** Agents route around checks they can't pass. Count lint and
type suppressions (`eslint-disable`, `@ts-ignore`, `any`, `# noqa`, `# type: ignore`), skipped or
`.only` tests, and broad `catch` blocks that swallow errors, and flag growth in the window. Look
for tests that can't fail (asserting on mocks, snapshot churn accepted without reading) and for
flaky tests that get rerun rather than fixed. Checks: ban or ratchet suppressions, require a
reason on each, and fail on focused or skipped tests.

**6. Refactor signals.** Look for files that are both large and frequently changed, modules that
always change together, and growing TODO or dead-code counts (unused exports, files and
dependencies; a tool such as knip finds these). Cite the numbers: lines, change counts in the
window, and the PRs that hit the problem.

**7. Anything else that matters.** For example: check or test runtime creeping up, setup steps
that fail in a fresh clone, dependencies far behind or carrying known advisories, and stale
branches or PRs nobody owns.

**Ratchets for existing debt.** When a good check fires on many existing lines, propose a ratchet:
record today's count in a committed baseline and fail only when it goes up, so new code is held to
the rule while old code is paid down. local-config's shell lint, with its committed baseline, is a
worked example.

### 5. Hold each idea to the Steward's bar

Before filing, run the five checks of `steward-task-queue` section 6 against each idea: still
present on the default branch and not already covered by an open item; concrete recurring harm,
cited; desirable; worth its cost; concrete acceptance criteria. Also drop it when:

- the evidence is one instance, or a matter of taste;
- an open or closed issue already covers it. Search both: the `codebase-health` label
  (`repos/{o}/{r}/issues?labels=codebase-health&state=all`) with each issue's key line (step 6),
  then keywords for issues filed some other way. A match that is still open gets a comment with the new evidence. A match closed as
  not planned stays closed unless the new evidence changes the case, and then the new issue
  links it and says what changed;

File at most five issues a pass, best first. Three strong ones beat five thin ones.

**Vendored files belong to local-config.** `.claude/skills/`, the project `AGENTS.md` copy,
`.claude/REVIEW.base.md`, `.claude/settings.json` hook groups and the `Main checks` workflow come
from local-config's toolkit sync, and the next sync overwrites a project edit. An improvement to
one of those goes to `jclaw-labs/local-config` as its issue, with the project's evidence. The same
goes for a pattern seen across several projects. When the write to local-config is refused,
put the complete finding in the run report under `Not filed` so Jackson can carry it over.

### 6. File the findings

File each surviving idea as its own issue in the repo it belongs to, not as one checklist issue:
each is a separate queue task that the Steward triages and a worker claims on its own. The body
carries:

- a first line `<!-- codebase-health:<key> -->`, where `<key>` is a short stable slug for the
  idea, such as `check:no-floating-promises` or `refactor:src-api-client`;
- the problem, with the cited commits, PRs or issues and the measurements;
- the proposed change and where it runs;
- acceptance criteria a worker can verify, and a rough cost;
- the agent context block from `agent-provenance`.

Add the `codebase-health` label, creating it in the repo first if it is missing, and put the
issue in the queue's `Triage` state through the profile's field write (resolve the profile with
`steward-task-queue`'s `resolve-profile`; the Queue field is `tracker.fields.queue`). Leave
Priority, Ready, Claim and Touches to the Steward, which rates every `codebase-health` item that
passes as `High`, below only urgent bugs and Jackson's deadlines. A pass never moves anything into `Ready`, never
claims, and never edits another issue's fields.

### 7. Report

End the session with a short run report, which the scheduled task's run page keeps:

- the model the pass ran on (from `agent-provenance`) and the window, with its commit and PR
  counts;
- the issues filed, and comments added to existing issues;
- the ideas considered and dropped, one line each with the reason;
- inputs that were refused or unavailable, and any finding whose issue write was refused, in
  full, under `Not filed`.

## Common mistakes

- Filing a bug fix. File the missing check that would have caught it, or nothing.
- Proposing a GitHub Actions job, or triggering one to test a check.
- Filing a check without running it on the tree first.
- Moving an item to `Ready`, setting its priority, or opening a PR to "save the worker a step".
- Editing a vendored toolkit file in the project instead of filing on local-config.
- Running in a work repository.
