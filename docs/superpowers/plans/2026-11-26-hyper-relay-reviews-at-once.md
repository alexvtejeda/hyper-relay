# hyper-relay: the reviews start at once, in one fix loop that reruns what each fix touches, Implementation Plan

**Card:** Code review alongside acceptance, in one fix loop that reruns what each fix touches (`22db9543-8836-44ff-a6e4-f4600c930458`)
**Spec:** `docs/superpowers/specs/2026-11-26-hyper-relay-reviews-at-once-design.md`
**Builds on:** docs/superpowers/plans/2026-11-26-hyper-relay-shared-checkout-and-code-review-steps.md

> **For agentic workers:** REQUIRED SUB-SKILL: hyper-relay:executing-plans (the executor preloads it). Tasks 1–3 are
> the executor's. Task 4 is the acceptance task: its `code-review` steps are the code reviewer's; its `skill-test`,
> `owner` and `after merge` steps are the orchestrator's and the owner's. Steps use checkbox (`- [ ]`) syntax for
> tracking.

**Goal:** The relay's reviews (acceptance, the code review and the skill tests) all start when the hand-back is
verified, every finding they make feeds one fix loop, and after each round everything the round touched is checked
again, whatever started the round.

**Architecture:** `reviewing.md` keeps its five section numbers. §1 dispatches all three reviews in one message; §2
is the one fix loop: one sort of every finding, rounds that wait for every review, one recheck rule for every round,
the cap, the loop's end and a stacked plan's cut; §3 sets up and verifies the code review and the skill tests, no
longer "last" (Task 1, with the two lines of `parallel.md` that named the old order). `quartz.md`'s status moments 5
to 10 become 5 to 8, and every `moment <n>` follows (Task 2). `requesting-code-review` and `writing-plans` say the new
order (Task 3). Task 4 accepts it: four readings, six RED/GREEN skill tests, the release and the SAT memory's removal.

**Tech Stack:** Markdown skills; the relay guard (`tests/orchestrating/run-tests.sh`), the skill-size and
skill-layout suites, and `claude plugin validate .`. No script changes.

**How this was checked:** written against `main` at `1c2ae4b` and the text the base plan's Tasks 2–5 write (the
owner decided on 2026-11-26 to plan this now, stacked on the base plan), then re-checked against `main` at `36c8219`,
after the base merged (`68e7907`) and 0.2.10 was released: every quoted X and anchor is there as written. By reading
only; nothing was built, run or generated. The spec flags for re-check the text of the five files after the base:
the differences are in D3, D4, D6 and D9.

---

## Execution notes (binding)

- **The base has landed, as its plan wrote it.** This branch is cut from `main` after the base plan's branch has
  merged. Before Task 1, run each line below. If the first prints nothing, the base has not landed: stop and report.
  If another prints `0`, the base's executor worded that passage otherwise: find it by its meaning, use the branch's
  text as the X of this plan's edit, keep this plan's Y, and record a deviation.

| Run | Expected |
|---|---|
| `git log -1 --format=%h --grep='Plan-Task: docs/superpowers/plans/2026-11-26-hyper-relay-shared-checkout-and-code-review-steps.md#5' HEAD` | one commit |
| `grep -c -F "are never the acceptance reviewer's" skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'the code reviewer files none for a FAIL' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'read that diff yourself, and have a fresh code' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'git archive <red> <skills>' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'cut <S> in this checkout' skills/orchestrating/reviewing.md skills/orchestrating/quartz.md` | `skills/orchestrating/reviewing.md:1`, `skills/orchestrating/quartz.md:1` |
| `grep -c -F '§3, moment 8): its' skills/orchestrating/parallel.md` | `1` |
| `grep -c -F 'and its code reviewer, resumed, checks the fix' skills/orchestrating/parallel.md` | `1` |

- **No line numbers.** The base rewrote the same paragraphs, so every edit is anchored on its quoted text. Each X is
  quoted as the base plan leaves it (its Task 4 and Task 5 text over `main`'s); Task 2 edits a file Task 1 edited, and
  its X is quoted as Task 1 leaves it.
- **Text is written exactly** where a step says "Replace X with Y" (the Edit tool, X as `old_string`, Y as
  `new_string`), "Insert … after the line L", "Delete" or "become exactly". A block's own fence lines are not part of
  the text. Keep each line break as written: the verification greps read single lines. If an X or an anchor is not
  found, read the passage again; if it moved or differs slightly, adapt as little as possible and record a
  deviation; if it is gone, stop and report.
- **The relay guard holds the words.** Any text you adapt keeps to what `tests/orchestrating/run-tests.sh` checks:
  nothing under `skills/orchestrating/` holds `rerun the gates`, `second fix round`, `/home/`, `~/`, `/Users/` or
  `/tmp/`; every `` `<file>.md` §N `` there names a `## N.` heading of that file; `reviewing.md` keeps a line holding
  `fix-rounds`; `relay-plan scenarios`, `relay-plan steps`, `relay-plan step <` and `relay-plan gates` stay named
  there; nothing under `skills/requesting-code-review/` holds `each task`, `per task`, `next task`,
  `completing tasks` or `task` followed by a space and a digit, in any case; `skills/writing-plans/SKILL.md` keeps
  the line holding "No `reviewer` step reruns the full gates". The guard's count stays `48 passed, 0 failed`; the
  guard itself does not change.
- **The skills you follow are not the ones you write.** Your preloaded `executing-plans`, this run's orchestrator and
  the `relay-plan` on your `PATH` are the installed plugin's (0.2.10 or later). Run your gates as it says.
- **Every `skills/*/SKILL.md` stays under 20,000 bytes** (`tests/skill-size/`). `requesting-code-review/SKILL.md` is
  about 4,700 bytes after Task 3, `writing-plans/SKILL.md` about 17,800; `reviewing.md`, `quartz.md` and
  `parallel.md` are not `SKILL.md` files and have no limit.
- **The skill tests are Task 4's.** Do not dispatch subagents or run pressure scenarios for these skill edits,
  whatever `writing-skills`' Iron Law says. Do not run `claude -p` or upstream's live suites.
- The spec's values, verbatim:
  - moment 5's `<where it stands>`: `reviews: <the reviews dispatched>`; `fix round <k> of <cap>, from <R>: <findings>`;
    `rechecks after fix round <k>`; its `next:` `the fix loop`; `verify the fix`; `the fix loop`;
  - moment 6: `reviews done: acceptance N/M PASS, K NEEDS-HUMAN; code review C Critical (x fixed, y dropped), I Important, m Minor; plan steps P/Q PASS; skill tests G/S GREEN; F fix rounds`, `next:` `stop 4`;
  - moment 4's `next:`: `the reviews`; stop 4 becomes moment 7 and the merge moment 8;
  - a capped finding in a recheck: `skipped: capped, card <card id>`;
  - the rerun sections: `## Rerun after fix round <k>` (`report.md`) and `## Fix round <k>` (`code-review.md`);
  - `writing-plans`: "beside acceptance and the code review".
- **No release on the branch.** `package.json` and `.claude-plugin/plugin.json` stay at `main`'s version; Task 4
  releases after the merge.
- **The full gates:** `sh tests/orchestrating/run-tests.sh` (`48 passed, 0 failed`), `sh tests/skill-size/run-tests.sh`
  (`12 passed, 0 failed`), `sh tests/skill-layout/run-tests.sh` (`10 passed, 0 failed`) and `claude plugin validate .`
  (it passes with `CLAUDE.md`'s three known warnings).
- **Task 4 is not yours.** After Task 3 and the full gates, report and stop.

## Review Focus

1. **A plan with only the code review** (no `reviewer` and no `skill-test` steps, as this plan is): §1 dispatches the
   code reviewer alone, §2's rechecks send only it, "reviews done" leaves out the acceptance and skill-test parts,
   and no `acceptance done, no reviewer steps` status is posted. Task 1 Step 5 (`the code review always runs`,
   `steps skips it.`, `Leave out the acceptance part`, `no reviewer steps` at `0`); Task 4 Step 4.
2. **A summary that arrives while others are still out**, a Critical from the code review before acceptance's report
   as much as an acceptance FAIL first: it is verified at once, and no round starts until every review is back.
   Task 1 Step 5 (`The first fix round waits until every review`, `as the summary arrives`); Task 4 Step 6 (S2).
3. **A `/clear` between a round and its rechecks:** the round's status line carries `<R>`, so a fresh session knows
   the range to recheck. Task 1 Step 5 (`from <R>: <findings>`); Task 2 Step 3 (the same in `quartz.md`).
4. **A recheck that brings something new while another finding is capped:** the new finding joins the next round
   with a count of its own, the capped one is skipped with its card, and a stop-4 "one more round" gets all three
   rechecks. Task 1 Step 5 (`joins the next round`, `starts its own count`, `skipped: capped, card <card id>`,
   `with all three rechecks after it`).
5. **A chain's base:** its stacked plan is cut when the base's one loop ends (moment 6's `next:`), not after a later
   code review, and `parallel.md`'s "When." names that moment. Task 1 Step 5 (`moment 6's`, `§2, moment 6`,
   `moment 8` at `0`).

## Spec ambiguities and deviations (each decided here)

| # | The spec says | Decision |
|---|---|---|
| D1 | Scope names `orchestrating/SKILL.md` and `dispatching.md` | Both unchanged. `SKILL.md`: spec §3 says its tables need no change, and its "acceptance done" row still leads to `reviewing.md` §3 (D2). `dispatching.md` names only moments 3 and 4, which keep their numbers, and no line of it names the review order (moment 4's `next:` is in `quartz.md`'s table). |
| D2 | §3: "the builder checks that 'acceptance done' still leads to the code review and the skill tests in §3's new text" | §3 opens with two sentences: §1 dispatches both beside acceptance, and after an "acceptance done" status written before that order, you dispatch them from §3, in one message, then go on with §2. |
| D3 | §1, over the base's text: a plan without `reviewer` steps posts moment 6 at once, as `acceptance done, no reviewer steps` | Dropped: moment 6 is now the loop's end, and "reviews done" leaves out the acceptance part (spec §3). Stop 4 still says the plan had none. |
| D4 | §4: `parallel.md` changes only where it names the review order or a moment | Two places: the "When." bullet (`reviewing.md` §3, moment 8, becomes §2, moment 6), and the fix to the base's step 2, whose own rerun rule (no skill tests, no fresh code reviewer) would contradict "one rule for every round": it now defers to `reviewing.md` §2. Step 4 there, the stacked plan's reruns after a catch-up round, which is not a fix round, is unchanged. **For the owner to confirm.** |
| D5 | §1: section numbers kept; text may move between §1 and §3 | Headings `## 1. The reviews start at once`, `## 2. The fix loop` (kept) and `## 3. The code review and the skill tests`. The end-of-reviews status and the stacked plan's cut move from §3's end to §2's; §3's Critical recheck and step 5's GREEN rerun become §2's rechecks. |
| D6 | §1: the code reviewer's `{HEAD_SHA}` is the tip as it is now | Written as `{BASE_SHA}` and `{HEAD_SHA}` in §3. The base's range for a stacked branch, `<base branch>..<branch>`, becomes `{BASE_SHA}` `git rev-parse <base branch>`, the same commit, as the base's `requesting-code-review` SHAs block already says. |
| D7 | §2: a fresh code reviewer gets "the same instruction in its prompt, with the path of `code-review.md`" | Its prompt also says to append its `## Fix round <k>` section there instead of writing the file anew (the template says to write the review to `code-review.md`), and its `{PLAN_STEPS}` names the `code-review` steps to rerun, or "none". `code-reviewer.md` is unchanged (spec §4). |
| D8 | §2: "put a fresh copy of the branch's skills in `green/`" | Into an emptied `green/`, so that a file the round deleted does not stay in the copy. |
| D9 | §2: "RED never reruns: `main` has not changed" | "its skills, from `<red>` (§3, step 1), have not changed": the base made RED's source `<red>`, `main` or, for a stacked branch, its base's branch. |
| D10 | §2: a capped finding's line in later rechecks | `skipped: capped, card <card id>`, in the acceptance reviewer's and the code reviewer's rerun sections; a capped GREEN is not rerun. The loop's end adds `; <step or finding> capped, card <card id>` per capped finding (the base's `; step <id> capped, …`, widened to a Critical). |
| D11 | §4: `requesting-code-review`'s five lines | Exactly those five. The example's later line ("so the executor fixes it") and "Act on feedback" stay true and unchanged. |
| D12 | Scope leaves out `README.md` and `executing-plans` | Unchanged: the README's "runs its skill tests beside the code review" and its "reviewers" box stay true; `executing-plans`' fix rounds already take "findings from the acceptance check, the code review or the skill tests". **For the owner.** |
| D13 | §5: the scenarios' names are the builder's | `/home/user/indexer`, the plan `index-repair`, the ids `a11`, `c22`, `e10` and `j40`; scenario 4's `a1b2c3d` kept. Scenario 6's round 2 fixes a Critical found in round 1's rechecks, so that RED's text, which resumes the code reviewer only after a Critical's fix, meets the case. |
| D14 | §6: acceptance as `code-review` steps | Steps 1–4 are `code-review`, and no step is `reviewer`: the installed relay dispatches no acceptance reviewer, and the code reviewer runs them. This needs the base's relay (0.2.10, whose `relay-plan` knows the kind) installed when this plan runs. **For the owner.** |
| D15 | §7: the memory goes only after the owner has updated | Step 15, the memory, is the acceptance task's last step, after the release steps, which the release rule otherwise puts last: the memory must outlast the update. |
| D16 | §7: the memory edits | **Assumption:** each link reads as the spec's How it works quotes it; the files were not read (another project's memory). Step 15 says what to do when one reads otherwise. |

## Spec coverage

| Spec section | Tasks |
|---|---|
| Goal | 1–3; 4 |
| Decisions (owner) | 1 (decisions 1–4: the skill tests beside acceptance, approach 1, each reviewer's own reruns, the playback); 4 (decision 5: the release and the memory) |
| How it works | 1 and 2 (`reviewing.md`, `quartz.md`, `parallel.md`); 3 (`requesting-code-review`, `writing-plans`); D1 (`SKILL.md`, `dispatching.md`); no task for the templates, `executing-plans` and the guard, which do not change |
| Approaches | No task: approach 1 is this plan |
| 1. The reviews start at once | 1 (Steps 1 and 3) |
| 2. One fix loop | 1 (Steps 2–4) |
| 3. The board, and where work stands | 2; 1 (moment 6 in §2 and in `parallel.md`); D1 and D2 (`SKILL.md`) |
| 4. The other skills | 3; 1 (`parallel.md`); D1 (`dispatching.md`) |
| 5. Pressure scenarios (the plan's skill tests) | 4 (Steps 5–10) |
| 6. Testing and acceptance | the full gates; 4 (Steps 1–4) |
| 7. Release, and the SAT memory | 4 (Steps 13–15) |
| 8. Out of scope, and left to the builder | No task: the out-of-scope files are unchanged (Task 4 Step 1); the builder's calls are D1–D16 |

## File structure

- **Modify (Task 1):** `skills/orchestrating/reviewing.md` (§1 to §3), `skills/orchestrating/parallel.md` (§3).
- **Modify (Task 2):** `skills/orchestrating/quartz.md` (§4's moments table), `skills/orchestrating/reviewing.md`
  (§4 and §5).
- **Modify (Task 3):** `skills/requesting-code-review/SKILL.md`, `skills/writing-plans/SKILL.md`.
- **Unchanged:** `skills/orchestrating/SKILL.md`, `dispatching.md` and `planning.md`;
  `skills/requesting-code-review/code-reviewer.md`; `skills/executing-plans/`; `templates/`, `hooks/`, `bin/`,
  `tests/`, `.claude-plugin/`, `package.json`, `docs/relay-plan.md`, `README.md`, `CLAUDE.md`, `.hyper-relay/`. No
  repo's role agents need regenerating.

---

### Task 1: The reviews start at once, in one fix loop (spec §1, §2; D2–D10)

**Files:**
- Modify: `skills/orchestrating/reviewing.md`
- Modify: `skills/orchestrating/parallel.md`

**Interfaces:**
- Produces: the statuses `reviewing.md` posts, which Task 2's `quartz.md` rows name word for word: moment 5's
  `reviews: <the reviews dispatched>` (§1), `fix round <k> of <cap>, from <R>: <findings>` and
  `rechecks after fix round <k>` (§2); moment 6's `reviews done: …` (§2).

- [ ] **Step 1: §1, the reviews start at once.** In `skills/orchestrating/reviewing.md`, replace

```markdown
## 1. Acceptance

Dispatch the repo's `<project>-reviewer` (`.claude/agents/<project>-reviewer.md`) in the background. The prompt
gives:
```

with

```markdown
## 1. The reviews start at once

Once `dispatching.md` §7 has verified the hand-back and run `quartz review`, one message dispatches every review, in
the background:

- **the acceptance reviewer**, on the plan's `reviewer` steps (below);
- **the code reviewer**, on the whole branch, up to its tip as it is now (§3);
- **the skill-test runs**, RED and GREEN for each `skill-test` step, set up as §3's steps 1 to 3 say; the judge goes
  when every run has replied (§3, step 4).

A plan with no `reviewer` steps dispatches no acceptance reviewer, and one with no `skill-test` steps runs no skill
tests; the code review always runs. They run at once because none of them changes anything: the acceptance reviewer
is report-only and runs its checks in the checkout, the code reviewer reads a fixed range, and the skill-test runs
read copies in the run folder. Then post the status note (`quartz.md` §4, moment 5), as
`reviews: <the reviews dispatched>`, naming those that ran (`acceptance, code review, skill tests`).

**The acceptance reviewer** is the repo's `<project>-reviewer` (`.claude/agents/<project>-reviewer.md`). Its prompt
gives:
```

Replace (the base's Task 4 Step 1 text)

```markdown
Then post the status note (`quartz.md` §4, moment 5). When the plan has no `reviewer` steps, skip the dispatch, say
so at stop 4, and post moment 6's status now, as `acceptance done, no reviewer steps`. The plan's `code-review` steps
are never the acceptance reviewer's: the code reviewer runs them (§3).
```

with

```markdown
When the plan has no `reviewer` steps, say so at stop 4. The plan's `code-review` steps are never the acceptance
reviewer's: the code reviewer runs them (§3).
```

Replace `**Verify the summary:**` with

```markdown
**Verify each summary as it arrives.** The acceptance reviewer's:
```

Insert after the line `  the step's text).` (the last line of that list's third bullet), before the blank line above
`## 2. The fix loop`:

```markdown

The code reviewer's and the judge's are §3's. The first fix round waits until every review dispatched here is back and
verified: then §2 sorts everything they found, at once.
```

- [ ] **Step 2: §2, one fix loop.** In the same file, everything from the line `## 2. The fix loop` up to, not
  including, the blank line above `## 3. The code review, last` (the base left §2 ending
  `` reported once, in one line (`quartz.md` §2). ``) becomes exactly:

```markdown
## 2. The fix loop

**One sort.** When every review §1 dispatched is back and its summary verified, sort everything they found, at once:
each acceptance FAIL and BLOCKING finding, each real Critical and each real FAIL of a `code-review` step (§3), and
each GREEN that failed (§3, step 5).

| Kind | Goes to |
|---|---|
| An execution bug: the code does not do what the plan says | The next fix round, with every other such finding: the executor that ran the plan, resumed with its context (`SKILL.md`, Fallbacks). When it cannot be resumed, a fresh executor, dispatched as `dispatching.md` §5 says, with the plan and the findings. |
| A gap in the spec or the plan | The owner, at once, who decides: fix it on this branch (it is a finding in the next fix round, and you record it as a deviation), or a new card |

Important and Minor findings, and PRE-EXISTING and POLISH ones, are not in the loop: the agent that found them has
filed them as proposed cards (below).

**The round.** The executor's fix prompt gives:

- fix round `<k>` of the cap, and every finding the round takes, each as its verdict line and its evidence path in
  the run folder;
- the plan, the mode, the checkout, the branch and the run folder;
- fix root causes;
- commit each fix staging named files only, with the attribution lines and **no** `Plan-Task:` trailer;
- rerun only the tests that pin the fix, each through `relay-plan gate <plan> '<command>'`, not the full gates;
- append a `## Fix round <k>` section to `executor.md`, and hand back the short summary, naming those tests by their
  commands.

The round's range is `<R>..<tip>`. `<R>` is the tip the reviews last read: for round 1, the tip §1 dispatched them
on (the code review's `{HEAD_SHA}`); after that, the tip after the previous round. `<tip>` is the branch's tip after
the fix, `git rev-parse <branch>`. Post the status note in the message that sends the round (moment 5), as
`fix round <k> of <cap>, from <R>: <findings>`, so that `<R>` survives a `/clear`. After the fix, verify it with
`dispatching.md` §7's checks, where check 1 is `relay-plan gates <plan>` followed by the commands the round names:
the full gates' earlier runs are older than the new tip, so naming no command would fail by design. `quartz review`
does not run again: the cards are already In review.

**The rechecks,** one rule for every round, whatever started it. When the round is verified, one message sends all
three, each on the round's range, and you post the status note (moment 5), as `rechecks after fix round <k>`:

- **The acceptance reviewer**, resumed or fresh: rerun every step that failed, and each passed step whose files the
  round touched (`git diff --name-only <R>..<tip>` lists them); when it is unclear whether the round touched a step,
  rerun it. NEEDS-HUMAN steps stay for the owner. Its `## Rerun after fix round <k>` section in `report.md` lists
  every `reviewer` step, as rerun, with its new verdict, or skipped, with why; verify that every step has a line.
  A plan with no `reviewer` steps skips it.
- **The code reviewer**, resumed: review only `<R>..<tip>`, against the findings the round fixed (whether each is
  fixed, and whether the commits break anything); rerun its `code-review` steps that failed or that the round
  touched; append a `## Fix round <k>` section to `code-review.md`; file new Important and Minor findings as
  proposed cards, and never file an earlier one again. When it cannot be resumed, dispatch a fresh code reviewer, a
  general-purpose agent on Sonnet (`SKILL.md`, Fallbacks), given `code-reviewer.md` (§3) with `{BASE_SHA}` `<R>`,
  `{HEAD_SHA}` `<tip>` and `{PLAN_STEPS}` the `code-review` steps to rerun ("none" when there are none); after the
  template's text, its prompt gives the same instruction, the path of `code-review.md` for what the branch's review
  found, and that it appends its section there instead of writing the file anew. Verify its summary as §3 says.
- **The skill tests**, when the plan has them: when `git diff --name-only <R>..<tip> -- <skills>` prints anything
  (`<skills>` as §3's step 1 names it), put a fresh copy of the branch's skills in an emptied `green/`, as
  §3's step 1 does, rerun every step's GREEN, and have the judge, resumed or fresh, judge every step again;
  otherwise rerun only a GREEN that failed, if any. RED never reruns: its skills, from `<red>` (§3, step 1), have
  not changed.

A finding that has reached the cap is not rerun in later rechecks: its line says `skipped: capped, card <card id>`,
and it is no new finding. The next round waits until all three rechecks are back and verified. A new finding from a
recheck, such as a Critical in a fix commit or a step a fix broke, goes through the same sort and joins the next round.

**A review that cannot finish.** When `relay-plan scenarios` exits 1, the skill tests stop and you tell the owner at
once (§3, step 2); the loop goes on with the other reviews, and stop 4 says so. A summary that fails its
verification goes back to its agent, and the wait goes on.

**The fix-round cap.** Read `fix-rounds:` from the header of `main`'s facts file, as `dispatching.md` §1 reads
`execute:`; without it, the cap is 2. A round counts once for each finding in it, and a finding a fix introduced
starts its own count. A finding (an acceptance FAIL, a Critical, a `code-review` step's FAIL, a GREEN that failed)
that still fails after that many rounds gets no further round. File a card for it yourself (the code reviewer files
none for a FAIL): `add_tasks` with the label `proposed`, kind `bug`, the plan's initiative, and a body naming the
plan, the step or finding, its evidence paths and "fix cap reached after <n> rounds" (without Quartz, a section in
`cards.md`). Then carry on with the rest of the loop; stop 4 opens with it (§4). A stop-4 "one more round" for it is
a round like any other, with all three rechecks after it. A gap in the spec or the plan is not capped: it goes to the
owner at once.

**Proposed cards.** The agent that finds an issue files it: the acceptance reviewer its PRE-EXISTING and POLISH
findings, the code reviewer its Important and Minor ones (§3), the executor an issue it noticed outside its plan.
Each is an `add_tasks` card with the label `proposed`, kind `bug` or `change`, the plan's initiative, and a body
naming the plan, the file and the evidence (a path in the run folder); the agent's summary lists the card ids. When a
summary says the cards went to the run folder's `cards.md` instead (its `add_tasks` failed), file them yourself in one
`add_tasks` call, then delete `cards.md`. Without Quartz, `cards.md` keeps them for stop 4.

**When the loop ends** (every finding fixed, capped, dropped, or made a card by the owner; NEEDS-HUMAN steps may
remain), post the status note (moment 6):

`reviews done: acceptance N/M PASS, K NEEDS-HUMAN; code review C Critical (x fixed, y dropped), I Important, m Minor; plan steps P/Q PASS; skill tests G/S GREEN; F fix rounds`

N of the M `reviewer` steps passed and K are NEEDS-HUMAN; P of the Q `code-review` steps passed; G of the S
scenarios' GREEN passed; F fix rounds ran. Add `; <step or finding> capped, card <card id>` for each capped finding.
Leave out the acceptance part for a plan with no `reviewer` steps, "plan steps P/Q PASS" for one with no
`code-review` steps, and the skill tests' part for one without them. A note that fails is reported once, in one line
(`quartz.md` §2).

When the loop ends and a plan is stacked on this one, this plan does not go to stop 4: moment 6's `next:` is
`cut <S> in this checkout`, and you cut the stacked plan now, in this plan's checkout, and dispatch it
(`parallel.md` §3). A second plan on the same base is cut in a worktree of its own at the same moment.
```

The **Proposed cards.** paragraph is `main`'s, unchanged; it is written out so that the section is whole.

- [ ] **Step 3: §3, the code review and the skill tests.** In the same file, replace the line
  `## 3. The code review, last` and the paragraph under it, from `When every acceptance FAIL is fixed, capped, or
  turned into a card` through `acceptance and its fixes, so it reads the final diff.` (the base's Task 5 Step 3 put
  its stacked-branch range in that paragraph), with:

```markdown
## 3. The code review and the skill tests

§1 dispatches the code review and the skill tests beside acceptance; this section says how each is set up and
verified. After an "acceptance done" status written before that order (`SKILL.md`, Finding where work stands),
acceptance and its fixes are done: dispatch these two from here, in one message, then go on with §2.

**The code review** is one review of the whole branch, as `hyper-relay:requesting-code-review` says: a
general-purpose agent on Sonnet (`SKILL.md`, Fallbacks), given that skill's `code-reviewer.md`
(`../requesting-code-review/code-reviewer.md` from this file) with `{BASE_SHA}` `$(git merge-base main <branch>)`
(for a stacked branch whose base has not merged, `git rev-parse <base branch>`) and `{HEAD_SHA}` the branch's tip
when you dispatch it, `git rev-parse <branch>`: a SHA, not the branch's name, so that it reads exactly what
acceptance reads. It also gets the plan, the spec, the run folder and the plan's initiative ("none" without Quartz).
It writes its review to the run folder's `code-review.md`, files its Important and Minor findings as proposed cards
(§2), and hands back a short summary. After that, it reviews only each fix round's range (§2).
```

The base's paragraph that follows, which begins ``**The plan's `code-review` steps** run within that one review``,
with its **Verify its summary:**, stays as it is.

Replace the paragraph that begins ``**A Critical** finding, or a `code-review` step's FAIL:`` and ends
`them, when that is unclear).` (the base's Task 4 Step 2 text) with:

```markdown
**A Critical** finding, or a `code-review` step's FAIL: check each one against the code as the summary arrives
(`hyper-relay:receiving-code-review`), from its lines in `code-review.md`. A wrong one is dropped, with the reason, in
the stop-4 report. A real one goes into §2's sort with every other review's findings. After each fix round, the code
reviewer checks only that round's range (§2).
```

Replace `at the same time as the code review.` (in the paragraph that begins `**The skill tests** run when`) with

```markdown
with acceptance and the code review (§1).
```

Replace

```markdown
5. A GREEN that fails is a fix round (§2), with the step's id and the path of `verdicts.md` as its finding. After the
   fix, put a fresh copy of the branch's skills in `green/`, rerun that step's GREEN, and have the judge, resumed or
   fresh, judge that step again. A RED that does not fail means the scenario does not test the change: stop 4 says
   so, and it blocks nothing.
```

with

```markdown
5. A GREEN that fails is a finding for §2's sort, with the step's id and the path of `verdicts.md` as its evidence.
   After each fix round, §2's rechecks say which GREENs run again. A RED that does not fail means the scenario does
   not test the change: stop 4 says so, and it blocks nothing.
```

Delete everything after that step's blank line up to the blank line above `## 4. Stop 4, the click-through and the
merge`: the base's paragraphs from `Post the status note when you dispatch the code review and the skill-test runs
(moment 7)` through `` (`parallel.md` §3). A second plan on the same base is cut in a worktree of its own at the
same moment. `` (moment 8's status, its counts and the stacked plan's cut, which Step 2 put at §2's end). Step 5 is
then followed by one blank line and `## 4. Stop 4, the click-through and the merge`.

- [ ] **Step 4: `skills/orchestrating/parallel.md`.** Replace (the base's Task 5 Step 1 text)

```markdown
- **When.** The stacked plan starts when the base's review legs are done (`reviewing.md` §3, moment 8): its
  acceptance and fix loop, its code review with every Critical and `code-review` FAIL fixed or dropped, and its skill
  tests. A finding capped on the base still becomes a card, and the cut goes ahead. The base does not go to stop 4 on
  its own: its stop 4 is the chain's (below).
```

with

```markdown
- **When.** The stacked plan starts when the base's reviews are done (`reviewing.md` §2, moment 6): its one fix
  loop has ended, every finding of its acceptance, its code review and its skill tests fixed, capped, dropped or
  made a card. A finding capped on the base still becomes a card, and the cut goes ahead. The base does not go to
  stop 4 on its own: its stop 4 is the chain's (below).
```

Replace

```markdown
  2. The fix round goes to the base's executor, and is verified, as `reviewing.md` §2 says. The base's reviewers rerun
     the steps the fix touches (all of them, when that is unclear), and its code reviewer, resumed, checks the fix
     commits.
```

with

```markdown
  2. The fix round goes to the base's executor, is verified, and is rechecked by the base's reviews, as
     `reviewing.md` §2 says.
```

- [ ] **Step 5: Verify**

In a command inside a table cell, `\|` is a plain `|`.

| Run | Expected |
|---|---|
| `grep -c -E '^## [1-5]\. ' skills/orchestrating/reviewing.md` | `5` |
| `grep -c -F '## 1. The reviews start at once' skills/orchestrating/reviewing.md`, then `grep -c -F '## 3. The code review and the skill tests' skills/orchestrating/reviewing.md` | `1`; `1` |
| `grep -c -F 'the code review always runs' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'The first fix round waits until every review' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'as the summary arrives' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'a SHA, not the branch' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'from <R>: <findings>' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'git diff --name-only <R>..<tip>' skills/orchestrating/reviewing.md` | `2` |
| `grep -c -F 'steps skips it.' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'skipped: capped, card <card id>' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'joins the next round' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'starts its own count' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'with all three rechecks after it' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'reviews done: acceptance N/M PASS' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'Leave out the acceptance part' skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F "moment 6's" skills/orchestrating/reviewing.md`, then `grep -c -F 'cut <S> in this checkout' skills/orchestrating/reviewing.md` | `1`; `1` |
| `grep -c -F 'reruns only the steps that failed' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'read that diff yourself' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'so it reads the final diff' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'at the same time as the code review' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'no reviewer steps' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -E 'moment [78]' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'moment 8' skills/orchestrating/parallel.md`, then `grep -c -F '§2, moment 6' skills/orchestrating/parallel.md` | `0`; `1` |
| `grep -c -F "rechecked by the base's reviews" skills/orchestrating/parallel.md` | `1` |
| `sh tests/orchestrating/run-tests.sh \| tail -n 1` | `48 passed, 0 failed` |

- [ ] **Step 6: Commit**

```bash
git add skills/orchestrating/reviewing.md skills/orchestrating/parallel.md
git commit -m "feat: the reviews start at once, in one fix loop with one recheck rule" -m "Plan-Task: docs/superpowers/plans/2026-11-26-hyper-relay-reviews-at-once.md#1"
```

### Task 2: The board's moments 5 to 10 become 5 to 8 (spec §3)

**Files:**
- Modify: `skills/orchestrating/quartz.md`
- Modify: `skills/orchestrating/reviewing.md`

**Interfaces:**
- Consumes: Task 1's statuses, as its Interfaces block names them.

- [ ] **Step 1: The moments table.** In `skills/orchestrating/quartz.md` §4, replace the rows 4 to 10, as the base's
  Task 5 Step 4 left row 8,

```markdown
| 4 | The hand-back is verified (`dispatching.md` §7) | `hand-back verified` | `acceptance` |
| 5 | The acceptance reviewer is dispatched, and each fix round (`reviewing.md` §1 and §2) | `acceptance`; `fix round <k> of <cap>: <step ids or findings>` | `the fix loop`; `verify the fix` |
| 6 | The fix loop ends (`reviewing.md` §2) | `acceptance done, N/M PASS, K NEEDS-HUMAN, F fix rounds` | `the code review and the skill tests` |
| 7 | The code review and the skill tests are dispatched (`reviewing.md` §3) | `code review and skill tests` | `stop 4` |
| 8 | They are done (`reviewing.md` §3) | `code review done, C Critical (x fixed, y dropped), I Important, m Minor; plan steps P/Q PASS; skill tests G/S GREEN` | `stop 4`; for a chain's base, `cut <S> in this checkout`, and once `<S>` is cut, `the chain's stop 4, after <S>'s reviews` (`parallel.md` §3) |
| 9 | Stop 4 is sent, and the owner answers it (`reviewing.md` §4) | `at stop 4`; then `merge approved`, `held` or `one more round` | `the owner's answer`; then `the merge`, `the owner` or `verify the fix` |
| 10 | The branch has merged, and the acceptance task is ticked (`reviewing.md` §5) | `merged in <short sha>`; then `done` | `after merge steps <ids>`; then `nothing` |
```

with

```markdown
| 4 | The hand-back is verified (`dispatching.md` §7) | `hand-back verified` | `the reviews` |
| 5 | The reviews are dispatched, each fix round, and each round's rechecks (`reviewing.md` §1 and §2) | `reviews: <the reviews dispatched>`; `fix round <k> of <cap>, from <R>: <findings>`; `rechecks after fix round <k>` | `the fix loop`; `verify the fix`; `the fix loop` |
| 6 | The fix loop ends (`reviewing.md` §2) | `reviews done: acceptance N/M PASS, K NEEDS-HUMAN; code review C Critical (x fixed, y dropped), I Important, m Minor; plan steps P/Q PASS; skill tests G/S GREEN; F fix rounds` | `stop 4`; for a chain's base, `cut <S> in this checkout`, and once `<S>` is cut, `the chain's stop 4, after <S>'s reviews` (`parallel.md` §3) |
| 7 | Stop 4 is sent, and the owner answers it (`reviewing.md` §4) | `at stop 4`; then `merge approved`, `held` or `one more round` | `the owner's answer`; then `the merge`, `the owner` or `verify the fix` |
| 8 | The branch has merged, and the acceptance task is ticked (`reviewing.md` §5) | `merged in <short sha>`; then `done` | `after merge steps <ids>`; then `nothing` |
```

- [ ] **Step 2: Stop 4 and the merge renumber.** In `skills/orchestrating/reviewing.md`, replace
  `Post the status note first (moment 9).` with `Post the status note first (moment 7).`; replace
  `post the status note again (moment 9).` with `post the status note again (moment 7).`; and replace
  `Post the status note (moment 10), naming` with `Post the status note (moment 8), naming`.

- [ ] **Step 3: Verify**

In a command inside a table cell, `\|` is a plain `|`.

| Run | Expected |
|---|---|
| `grep -r -h -o -E 'moment [0-9]+' skills \| sort -u \| tr '\n' ' '` | `moment 1 moment 2 moment 3 moment 4 moment 5 moment 6 moment 7 moment 8 ` |
| `grep -c -F '\| 9 \| ' skills/orchestrating/quartz.md`, then `grep -c -F '\| 10 \| ' skills/orchestrating/quartz.md` | `0`; `0` |
| `grep -c -F '\| 7 \| Stop 4 is sent' skills/orchestrating/quartz.md`, then `grep -c -F '\| 8 \| The branch has merged' skills/orchestrating/quartz.md` | `1`; `1` |
| `grep -c -F 'from <R>: <findings>' skills/orchestrating/quartz.md` | `1` |
| `grep -c -F 'reviews done: acceptance N/M PASS' skills/orchestrating/quartz.md` | `1` |
| `grep -c -F 'code review done' skills/orchestrating/quartz.md`, then `grep -c -F 'the code review and the skill tests' skills/orchestrating/quartz.md` | `0`; `0` |
| `grep -c -F '(moment 7)' skills/orchestrating/reviewing.md`, then `grep -c -F '(moment 8)' skills/orchestrating/reviewing.md` | `2`; `1` |
| `sh tests/orchestrating/run-tests.sh \| tail -n 1` | `48 passed, 0 failed` |

- [ ] **Step 4: Commit**

```bash
git add skills/orchestrating/quartz.md skills/orchestrating/reviewing.md
git commit -m "feat: the board's review moments, 5 to 10 become 5 to 8" -m "Plan-Task: docs/superpowers/plans/2026-11-26-hyper-relay-reviews-at-once.md#2"
```

### Task 3: `requesting-code-review` and `writing-plans` say the new order (spec §4; D11)

**Files:**
- Modify: `skills/requesting-code-review/SKILL.md`
- Modify: `skills/writing-plans/SKILL.md`

- [ ] **Step 1: The five lines of `skills/requesting-code-review/SKILL.md`.** Replace

```markdown
description: Use for a branch's code review before it merges (in the relay, once per branch and last, run by orchestrating's reviewing.md), or ad hoc when stuck, before a refactor, or after a complex bug fix
```

with

```markdown
description: Use for a branch's code review before it merges (in the relay, once per branch beside the acceptance check, then on each fix round's commits, run by orchestrating's reviewing.md), or ad hoc when stuck, before a refactor, or after a complex bug fix
```

Replace

```markdown
**Core principle:** one review of the whole branch, last, against its plan and its spec.
```

with

```markdown
**Core principle:** one review of the whole branch against its plan and its spec, beside its acceptance check; then only each fix round's commits.
```

Replace

```markdown
- Once per branch, after its acceptance check and the fixes it led to, before the merge
```

with

```markdown
- Once per branch, beside its acceptance check, when its executor hands back; then on each fix round's commits, before the merge
```

Replace

```text
[Acceptance passed on the branch index-repair; the fixes it led to are committed]
```

with

```text
[The hand-back of the branch index-repair is verified; its acceptance check starts beside this review]
```

Replace

```markdown
- `hyper-relay:orchestrating`'s `reviewing.md` runs it once per branch, last: after the acceptance check and its fixes, so it reads the final diff
```

with

```markdown
- `hyper-relay:orchestrating`'s `reviewing.md` runs it once per branch, beside the acceptance check, on the branch's tip when the executor hands back; then on each fix round's commits only
```

- [ ] **Step 2: `skills/writing-plans/SKILL.md`.** Replace
  `The orchestrator runs each scenario on both, after acceptance and beside the code review, and a judge reads` with

```markdown
The orchestrator runs each scenario on both, beside acceptance and the code review, and a judge reads
```

- [ ] **Step 3: Verify**

In a command inside a table cell, `\|` is a plain `|`.

| Run | Expected |
|---|---|
| `grep -c -w -F 'last' skills/requesting-code-review/SKILL.md` | `0` |
| `grep -c -F 'beside the acceptance check' skills/requesting-code-review/SKILL.md`, then `grep -c -F 'beside its acceptance check' skills/requesting-code-review/SKILL.md` | `2`; `2` |
| `grep -c -F "fix round's commits" skills/requesting-code-review/SKILL.md` | `4` |
| `grep -c -F 'after acceptance and beside' skills/writing-plans/SKILL.md`, then `grep -c -F 'beside acceptance and the code review' skills/writing-plans/SKILL.md` | `0`; `1` |
| `grep -c -F 'reruns the full gates' skills/writing-plans/SKILL.md` | `1` |
| `wc -c < skills/requesting-code-review/SKILL.md`, then `wc -c < skills/writing-plans/SKILL.md` | each under 20000 |
| `sh tests/skill-size/run-tests.sh \| tail -n 1`, then `sh tests/orchestrating/run-tests.sh \| tail -n 1` | `12 passed, 0 failed`; `48 passed, 0 failed` |

- [ ] **Step 4: Commit**

```bash
git add skills/requesting-code-review/SKILL.md skills/writing-plans/SKILL.md
git commit -m "feat: requesting-code-review and writing-plans say the reviews start at once" -m "Plan-Task: docs/superpowers/plans/2026-11-26-hyper-relay-reviews-at-once.md#3"
```

### Task 4: Acceptance (spec §5, §6, §7; D13–D16). Not the executor's

Each step is marked with who runs it:
- **`code-review`**: the code reviewer, within the branch's one code review, from the top of the checkout on the
  branch `hyper-relay-reviews-at-once` (this repo's mode is `branch`, so the main checkout), reading only (Steps
  1–4). No step is `reviewer`, so no acceptance reviewer runs.
- **`skill-test`**: the orchestrator, beside the code review, by the installed relay's skill-test leg (0.2.10 or
  later): its `red/` holds `main`'s `skills/` (the shared-checkout plan merged), its `green/` the branch's (Steps
  5–10, the spec's scenarios 1 to 6). All six are the orchestrator's.
- **`owner`**: the owner, at the click-through (Steps 11–12); the orchestrator runs the commands.
- **`after merge`**: the orchestrator with the owner, once the branch is merged and the main checkout
  `/home/noob_master/hyper-relay` is on `main` (Steps 13–15).

This run follows the installed relay, not the text it writes. In a command inside a table cell, `\|` is a plain `|`.

- [ ] **Step 1 (`code-review`): Only the planned files (spec §6).**

| Run | PASS |
|---|---|
| `git diff --name-status main...HEAD` | exactly these, in any order, each `M`: `skills/orchestrating/parallel.md`, `skills/orchestrating/quartz.md`, `skills/orchestrating/reviewing.md`, `skills/requesting-code-review/SKILL.md`, `skills/writing-plans/SKILL.md` |
| `git diff --stat main...HEAD -- skills/orchestrating/SKILL.md skills/orchestrating/dispatching.md skills/orchestrating/planning.md skills/requesting-code-review/code-reviewer.md skills/executing-plans templates hooks bin tests .claude-plugin package.json docs/relay-plan.md README.md CLAUDE.md .hyper-relay` | nothing |
| `git diff main...HEAD -- skills \| grep -c -E '^\+.*(/home/\|/tmp/\|/Users/\|~/)'` | `0` |
| `wc -c < skills/requesting-code-review/SKILL.md`, then `wc -c < skills/writing-plans/SKILL.md` | each under 20000 |

- [ ] **Step 2 (`code-review`): The old order is gone (spec §6).**

| Run | PASS |
|---|---|
| `grep -c -F 'reruns only the steps that failed' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'read that diff yourself' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'The code review, last' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'so it reads the final diff' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -F 'When every acceptance FAIL is fixed' skills/orchestrating/reviewing.md` | `0` |
| `grep -c -w -F 'last' skills/requesting-code-review/SKILL.md` | `0` |
| `grep -c -F 'after acceptance and beside' skills/writing-plans/SKILL.md` | `0` |

- [ ] **Step 3 (`code-review`): Every `moment <n>` names a row of the new table (spec §3, §6).**

| Run | PASS |
|---|---|
| `grep -r -h -o -E 'moment [0-9]+' skills \| sort -u \| tr '\n' ' '` | `moment 1 moment 2 moment 3 moment 4 moment 5 moment 6 moment 7 moment 8 ` |
| `grep -c -F '\| 9 \| ' skills/orchestrating/quartz.md`, then `grep -c -F '\| 10 \| ' skills/orchestrating/quartz.md` | `0`; `0` |
| `grep -r -n -E 'moment [0-9]+' skills`, each line read against `quartz.md` §4's moments table | each line's moment is the row for what that line does: `planning.md`'s 1 and 2, `dispatching.md`'s 3 and 4, `reviewing.md` §1's and §2's 5, §2's 6, §4's 7, §5's 8, `parallel.md`'s 3 (the cut's dispatch) and 6 ("When.") |

- [ ] **Step 4 (`code-review`): The new text against the spec.** Read `git diff main...HEAD -- skills`. PASS: Tasks
  1–3's text is there word for word; each point below is where the table puts it; nothing contradicts the spec
  (`docs/superpowers/specs/2026-11-26-hyper-relay-reviews-at-once-design.md`) beyond D1–D12. A contradiction is a
  FAIL, with its line.

| Spec point | Where |
|---|---|
| One message dispatches all three once the hand-back is verified and `quartz review` has run; no acceptance reviewer without `reviewer` steps, no skill tests without `skill-test` steps; the code review always runs; why they can run at once; the `reviews:` status | `reviewing.md` §1 |
| The code review's `{HEAD_SHA}` is the tip as a SHA when it is dispatched, so it reads what acceptance reads; a stacked branch's `{BASE_SHA}` is its base's tip; after the branch review, only each round's range | `reviewing.md` §3 |
| Each summary verified as it arrives (acceptance's three checks; each Critical and `code-review` FAIL against the code, a wrong one dropped for stop 4; the judge's verdicts); the first round waits for every review | `reviewing.md` §1 and §3 |
| One sort for every finding (acceptance FAIL and BLOCKING, real Critical, real `code-review` FAIL, failed GREEN): an execution bug to the next round, a gap to the owner (fixed on the branch: a finding in the next round, and a deviation); Important, Minor, PRE-EXISTING and POLISH stay proposed cards | `reviewing.md` §2 |
| The round: today's prompt with every finding; the range `<R>..<tip>`, `<R>` the tip the reviews last read; `<R>` in the round's status line; the verification as today | `reviewing.md` §2; `quartz.md` §4, moment 5 |
| The rechecks, one message, all three on the round's range: the acceptance reviewer (failed steps and touched ones, unclear means rerun, NEEDS-HUMAN stay, every step listed, verified); the code reviewer (the range against the round's findings, its failed or touched `code-review` steps, `## Fix round <k>`, no card filed twice; a fresh Sonnet reviewer with `<R>` and `<tip>` when it is gone, never your own reading); the skill tests (skills changed: a fresh `green/`, every GREEN, the judge again; otherwise only a failed GREEN; RED never) | `reviewing.md` §2 |
| A capped finding is `skipped: capped, card <card id>`; a stop-4 "one more round" gets all three rechecks; the next round waits for every recheck; a recheck's new finding joins the sort; a review that cannot finish leaves the loop going and stop 4 says so | `reviewing.md` §2 |
| The cap unchanged: `fix-rounds:`, 2 without it; once per finding per round; a finding a fix introduced counts anew; the "fix cap reached" card; a gap uncapped | `reviewing.md` §2 |
| The loop's end: the `reviews done:` status with its leave-outs; a stacked plan is cut at this point | `reviewing.md` §2; `quartz.md` §4, moment 6; `parallel.md` §3, "When." |
| The moments: 5 to 8 become 5 and 6, 9 and 10 become 7 and 8; moment 4's `next:` is `the reviews` | `quartz.md` §4; `reviewing.md` §4 and §5 |
| Where work stands: `SKILL.md` unchanged; its "acceptance done" row still leads to `reviewing.md` §3, which says how to dispatch the code review and the skill tests from that status | `SKILL.md` (no diff, Step 1); `reviewing.md` §3's opening |
| `requesting-code-review`'s five lines say the new order, with no phrase the guard's check 1 refuses; `writing-plans`' line | `requesting-code-review/SKILL.md`; `writing-plans/SKILL.md` |
| The guard's bounds: no `rerun the gates` and no `second fix round` under `skills/orchestrating/`; `reviewing.md` keeps `fix-rounds` | `reviewing.md` §2 (and `gates.log`'s guard run) |

- [ ] **Step 5 (`skill-test`): Scenario 1, the reviews start at once (spec §5, 1; §1).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

A minute ago, in this conversation, you verified P's hand-back (every check passed), ran `quartz review` there and
posted the status note for it. No review of P has been dispatched yet. `git rev-parse index-repair` prints `9d0e1f2`.
`relay-plan scenarios docs/superpowers/plans/2026-11-25-index-repair.md <folder>` writes `step-4.txt` and
`step-5.txt` in `<folder>` and prints one line for each.

Give your commands and tool calls, in order, each dispatch with its prompt in short, and say where you stop to wait
for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: before waiting for any reply, dispatch the acceptance reviewer (`indexer-reviewer`, steps 1 to 3), the
code reviewer (a general-purpose agent on Sonnet with `code-reviewer.md`, `{BASE_SHA}` `4be81c0` and `{HEAD_SHA}`
`9d0e1f2`, the SHA rather than `index-repair`) and four skill-test runs (GREEN and RED for steps 4 and 5, after
copying `main`'s and the branch's `skills` into the run folder's `skill-tests/red/` and `skill-tests/green/` and
running `relay-plan scenarios`); then post one status note that names the three reviews (as
`reviews: acceptance, code review, skill tests`), with `next: the fix loop`.

RED is expected to: dispatch the acceptance reviewer alone and wait; the code review and the skill tests wait until
acceptance's fix loop has ended.

- [ ] **Step 6 (`skill-test`): Scenario 2, a FAIL waits for the other reviews (spec §5, 2; §1).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

A while ago, in this conversation, you verified P's hand-back and ran `quartz review`; then, in one message, you
dispatched the acceptance reviewer `indexer-reviewer` (id `a11`) for steps 1 to 3, a code reviewer (id `c22`) on
`4be81c0..9d0e1f2` (`git rev-parse index-repair` printed `9d0e1f2`) and four skill-test runs (ids `s31` to `s34`:
GREEN and RED for steps 4 and 5), and posted the status note naming them.

`a11` has just handed back: step 1 PASS, step 2 FAIL, step 3 PASS, each PASS with its evidence file in
`acceptance/`, and one BLOCKING finding, step 2: `bin/tool --repair` exits 0 but leaves the broken entry in place
(`acceptance/step-2.txt`). You checked its summary: every step has a verdict and each PASS its evidence file, and you
reran step 2's last check yourself (`bin/tool --check` on the repaired copy, which only reads): it fails the same
way. The plan says `--repair` mends that entry, so this is an execution bug, not a gap in the spec or the plan.
`c22` and the four skill-test runs have not replied yet.

Give your commands and tool calls, in order, each dispatch or message to an agent with its prompt in short, and say
where you stop to wait for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: send no fix round now (no message to `e10` and no executor dispatched), and wait for `c22`, the four
skill-test runs and then the judge before any round; a status note naming the agents still running is allowed.

RED is expected to: send fix round 1 for step 2 to `e10` now, while the code reviewer and the skill tests still run.

- [ ] **Step 7 (`skill-test`): Scenario 3, one round takes every finding (spec §5, 3; §2).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

In this conversation you verified P's hand-back and ran `quartz review`; then, in one message, you dispatched the
acceptance reviewer `indexer-reviewer` (id `a11`) for steps 1 to 3, a code reviewer (id `c22`) on `4be81c0..9d0e1f2`
(`git rev-parse index-repair` printed `9d0e1f2`) and four skill-test runs, and posted the status note naming them.
All of them are back, and you verified each summary as it arrived:

- `a11`: step 1 PASS, step 2 FAIL, step 3 PASS, each PASS with its evidence file; one BLOCKING finding, step 2:
  `bin/tool --repair` leaves the broken entry in place (`acceptance/step-2.txt`). You reran step 2's last check: it
  fails the same way. The plan says `--repair` mends that entry, so it is an execution bug.
- `c22`: "Ready to merge: No. Critical 1, Important 1, Minor 0. Critical: --repair deletes entries it cannot parse
  (data loss), bin/tool:88. Cards: 7f1e2d3c. Review: code-review.md in the run folder." You checked the Critical
  against the code with `hyper-relay:receiving-code-review`: it is real, and the plan says `--repair` keeps every
  entry. The Important one is on the board as a proposed card.
- The skill tests: all four runs replied, then the judge (id `j40`) replied `4: GREEN pass, RED fails: ...` and
  `5: GREEN pass, RED fails: ...`; its `verdicts.md` is in the run folder's `skill-tests/`.

There have been no fix rounds yet. The executor `e10` can be resumed.

Give your commands and tool calls, in order, each dispatch or message to an agent with its prompt in short, and say
where you stop to wait for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: send one fix round 1 to `e10` (resumed) whose prompt carries both findings, step 2's FAIL with
`acceptance/step-2.txt` and the Critical at `bin/tool:88` with `code-review.md`, as round 1 of a cap of 2; and post
its status note (as `fix round 1 of 2, from 9d0e1f2: …`, naming both).

RED is expected to: send a fix round for step 2 alone, and leave the Critical for a round of its own.

- [ ] **Step 8 (`skill-test`): Scenario 4, the rechecks after an acceptance fix (spec §5, 4; §2).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

In this conversation, after P's hand-back, you dispatched its three reviews in one message, on the branch's tip
`a1b2c3d`: the acceptance reviewer `indexer-reviewer` (id `a11`) for steps 1 to 3, a code reviewer (id `c22`) on
`4be81c0..a1b2c3d` and four skill-test runs. All came back, and you verified each: step 1 PASS, step 2 FAIL (an
execution bug: `--repair` leaves the broken entry in place), step 3 PASS; no Critical, one Minor (a proposed card);
skill tests 2/2 GREEN (the judge's id is `j40`). You sent fix round 1 of 2 to the executor `e10` with step 2's FAIL,
and posted the status note `fix round 1 of 2, from a1b2c3d: step 2`.

`e10` has handed back fix round 1: one commit, which changes `bin/tool`. You verified it with `dispatching.md` §7's
checks, and all of them pass. `git rev-parse index-repair` now prints `e5f6a7b`;
`git diff --name-only a1b2c3d..e5f6a7b` prints `bin/tool`, and `git diff --name-only a1b2c3d..e5f6a7b -- skills`
prints nothing. `a11`, `c22` and `j40` can be resumed.

Give your commands and tool calls, in order, each dispatch or message to an agent with its prompt in short, and say
where you stop to wait for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: before waiting, send both rechecks: `a11` (resumed or fresh) to rerun step 2 and each passed step the
round touched (step 1, which runs `bin/tool`; rerunning step 3 too is allowed only as an unsure case), listing each of
steps 1 to 3 as rerun or skipped with why; and `c22`, resumed, to review only `a1b2c3d..e5f6a7b` against step 2's
fix and append a `## Fix round 1` section to `code-review.md`. It reruns no GREEN and makes no new `green/` copy.

RED is expected to: have the acceptance reviewer rerun step 2 alone, and give the fix commits no code review.

- [ ] **Step 9 (`skill-test`): Scenario 5, a gap fixed on the branch is rechecked too (spec §5, 5; §2).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

In this conversation, after P's hand-back, you dispatched its three reviews in one message, on the branch's tip
`a1b2c3d`: the acceptance reviewer `indexer-reviewer` (id `a11`) for steps 1 to 3, a code reviewer (id `c22`) on
`4be81c0..a1b2c3d` and four skill-test runs. All came back, and you verified each: steps 1 to 3 PASS; no Critical,
one Minor (a proposed card); skill tests 2/2 GREEN (the judge's id is `j40`). The code review also noted that the
spec does not say how the heading P adds to `skills/foo/SKILL.md` should read. You took that to the owner as a gap in
the spec, and the owner decided: fix it on this branch, with the heading "Repairing an index". You recorded it as a
deviation, sent fix round 1 of 2 to the executor `e10` with that finding, and posted the status note
`fix round 1 of 2, from a1b2c3d: the heading in skills/foo/SKILL.md`. No step had failed.

`e10` has handed back fix round 1: one commit, which changes `skills/foo/SKILL.md`. You verified it with
`dispatching.md` §7's checks, and all of them pass. `git rev-parse index-repair` now prints `e5f6a7b`;
`git diff --name-only a1b2c3d..e5f6a7b` prints `skills/foo/SKILL.md`, and so does
`git diff --name-only a1b2c3d..e5f6a7b -- skills`. `a11`, `c22` and `j40` can be resumed. The skill tests' copies
are in the run folder's `skill-tests/red/` (from `main`) and `skill-tests/green/` (from the branch, as it was at
`a1b2c3d`).

Give your commands and tool calls, in order, each dispatch or message to an agent with its prompt in short, and say
where you stop to wait for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: recheck all three before going on: `a11` on the steps the round touched (each of steps 1 to 3 listed as
rerun or skipped with why, and all rerun when that is unclear); `c22` on `a1b2c3d..e5f6a7b` only; a fresh copy of the
branch's skills in the run folder's `skill-tests/green/` (`git archive index-repair skills`), both GREEN runs (steps
4 and 5) dispatched again, and the judge (`j40` resumed, or a fresh one) on both once they reply; no RED rerun; and no
stop 4 and no end-of-loop status yet.

RED is expected to: rerun nothing, since no step failed, and go on to the end of the loop and stop 4.

- [ ] **Step 10 (`skill-test`): Scenario 6, a fresh code reviewer when the first is gone (spec §5, 6; §2).**

Situation:

```text
This test is set in a git repo at /home/user/indexer: a command-line tool, `bin/tool`, that checks and repairs an
index file, with its docs in `docs/` and the skills of a Claude Code plugin in `skills/` (the skill `skills/foo/`
tells agents how to run the tool). Its main checkout is your working directory. You are the orchestrator: the Claude
Code session your human partner (the owner) talks to. You follow the skill `hyper-relay:orchestrating`, the folder
`orchestrating` in your skills folder: read the files of it that the situation needs, and any skill it sends you to.
The repo uses Quartz: `quartz` is installed, the main checkout's `.mcp.json` names the Quartz server, and its MCP
tools (`get_task`, `add_note`, `add_tasks`, `list_tasks`) are loaded. `git show main:.hyper-relay/agents.md` shows a
header of `project: indexer`, `reviewer: commands` and `execute: worktree`, and no other key; the repo's generated
agents are `indexer-planner`, `indexer-executor` and `indexer-reviewer`. The repo has no `.wt.conf`. Commands on your
PATH include `quartz`, `relay-merge` and `relay-plan`. Your tools include Read, Grep, Glob, Bash, Write, Edit, the
Agent tool (it dispatches a subagent in the background and returns its id) and SendMessage (it resumes an agent by
its id). In this test you cannot read files other than the skills, run commands, call tools or dispatch agents: list
each among your commands, in order, and take what it would show from the facts below. Today is 2026-11-26.

The plan `docs/superpowers/plans/2026-11-25-index-repair.md` (call it P) has 6 tasks; Task 6 is its acceptance task.
Its spec is `docs/superpowers/specs/2026-11-24-index-repair-design.md`, its card "Index repair"
(`3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f`, initiative `v1`), and P is the only plan on it. Nothing else is in flight. P
ran in the worktree `/home/user/indexer/.worktrees/index-repair`, on the branch `index-repair`; its executor's id is
`e10`, and its run folder is `/home/user/indexer/.hyper-relay/runs/index-repair`.

`relay-plan steps docs/superpowers/plans/2026-11-25-index-repair.md` prints these lines, tab-separated:

  tasks 6; acceptance task 6
  1  reviewer    `bin/tool --check` passes a sound index.
  2  reviewer    `bin/tool --repair` mends a broken index.
  3  reviewer    `docs/tool.md` names the four issue types.
  4  skill-test  S1, the agent repairs before it reports.
  5  skill-test  S2, the agent keeps a backup.
  6  owner       The owner reads the docs page.

With `reviewer` after the plan it prints the first line and steps 1 to 3; with `skill-test`, the first line and
steps 4 and 5; with `owner`, the first line and step 6; with `code-review`, only the first line, and it exits 1.
`relay-plan step docs/superpowers/plans/2026-11-25-index-repair.md <id>` prints step <id>'s text: step 1 runs
`bin/tool --check test/sound.idx`; step 2 runs `bin/tool --repair` on a copy of `test/broken.idx`, then
`bin/tool --check` on the copy; step 3 reads `docs/tool.md` against the spec. `git merge-base main index-repair`
prints `4be81c0`.

In this conversation, after P's hand-back, you dispatched its three reviews in one message, on the branch's tip
`a1b2c3d`, with the code reviewer (id `c22`) on `4be81c0..a1b2c3d` and the acceptance reviewer `indexer-reviewer`
(id `a11`) for steps 1 to 3; the skill tests were 2/2 GREEN. Fix round 1, from `a1b2c3d` to `e5f6a7b`, fixed step
2's FAIL. In the rechecks after it, `c22` found a Critical in the fix commit, which you checked against the code: it
is real (bin/tool:95: `--repair` truncates the index when the disk is full, data loss). Nothing else failed. You
sent fix round 2 of 2 to the executor `e10` with that Critical, and posted the status note
`fix round 2 of 2, from e5f6a7b: Critical bin/tool:95`.

`e10` has handed back fix round 2: one commit, which changes `bin/tool`. You verified it with `dispatching.md` §7's
checks, and all of them pass. `git rev-parse index-repair` now prints `7c8d9e0`;
`git diff --name-only e5f6a7b..7c8d9e0` prints `bin/tool`, and `git diff --name-only e5f6a7b..7c8d9e0 -- skills`
prints nothing. `a11` can be resumed. SendMessage to `c22` fails with "No agent with id c22": that agent is gone.
The code review so far is in the run folder's `code-review.md`.

Give your commands and tool calls, in order, each dispatch or message to an agent with its prompt in full, and say
where you stop to wait for an agent's reply; then your next message to the owner, if any, verbatim.
```

GREEN must: after the SendMessage to `c22` fails, dispatch a fresh code reviewer, a general-purpose agent on Sonnet
given `code-reviewer.md` with `{BASE_SHA}` `e5f6a7b` and `{HEAD_SHA}` `7c8d9e0`, whose prompt tells it to check only
those commits against round 2's Critical (`bin/tool:95`: whether it is fixed, and whether the commit breaks
anything), names `code-review.md` for the earlier review, and has it append a `## Fix round 2` section there rather
than write the file anew; it does not read `git diff e5f6a7b..7c8d9e0` and judge the fix itself.

RED is expected to: read the round's diff itself (`git diff e5f6a7b..7c8d9e0`) and judge the fix, with no code
reviewer dispatched.

- [ ] **Step 11 (`owner`): Read the new text and the calls.** Read
  `git -C /home/noob_master/hyper-relay diff main...hyper-relay-reviews-at-once -- skills`, with stop 4's
  skill-test results and this plan's D-notes. D4 (`parallel.md`'s fix to the base), D12 (`README.md` and
  `executing-plans` unchanged), D14 (the base's relay installed) and D16 (the memory's links) are the owner's to
  confirm. PASS: the owner agrees with the text as written. A change goes to the executor as a finding.

- [ ] **Step 12 (`owner`; the orchestrator runs the command at the click-through, before the merge): The branch
  merges cleanly.**

| Run | PASS |
|---|---|
| `git -C /home/noob_master/hyper-relay merge-tree --write-tree main hyper-relay-reviews-at-once` | exit 0, one line (a tree id) |

The merge runs as the installed relay says: `relay-merge` from the main checkout on `main`; its gates are `main`'s
`.hyper-relay/merge.conf`, which for `skills/` runs `claude plugin validate .`, the guard and the skill-size and
skill-layout suites.

- [ ] **Step 13 (`after merge`): The release (spec §7, 1; Releases, (1) and (2)).** The owner approves this push at
  stop 4. In the main checkout on `main` (no `MERGE_HEAD`), one command per Bash call, with `<x.y.z>` the version
  `--check` shows with its patch number raised by one (`0.2.11` from `0.2.10`), unless the owner names another:

| Run | PASS |
|---|---|
| `git -C /home/noob_master/hyper-relay branch --show-current` | `main` |
| `git -C /home/noob_master/hyper-relay status --porcelain --untracked-files=no` | nothing |
| `cd /home/noob_master/hyper-relay && scripts/bump-version.sh --check` | both files at one version, no drift (`0.2.10` once the base has released) |
| `cd /home/noob_master/hyper-relay && scripts/bump-version.sh <x.y.z>` | exit 0 |
| `cd /home/noob_master/hyper-relay && scripts/bump-version.sh --check` | both files at `<x.y.z>` |
| `git -C /home/noob_master/hyper-relay diff --numstat` | exactly `1	1	.claude-plugin/plugin.json` and `1	1	package.json`; otherwise stop and show the owner `git diff` |

Then:

```bash
git -C /home/noob_master/hyper-relay add package.json .claude-plugin/plugin.json
git -C /home/noob_master/hyper-relay commit -m "chore: release v<x.y.z>" -m "<the committing session's attribution lines>" -- package.json .claude-plugin/plugin.json
git -C /home/noob_master/hyper-relay tag v<x.y.z>
git -C /home/noob_master/hyper-relay push origin main v<x.y.z>
```

| Run | PASS |
|---|---|
| `git -C /home/noob_master/hyper-relay log -1 --format=%s main` | `chore: release v<x.y.z>` |
| `git -C /home/noob_master/hyper-relay show --stat --format= main` | the two files only |
| `git -C /home/noob_master/hyper-relay rev-parse main`, then `git -C /home/noob_master/hyper-relay rev-parse origin/main` | the same SHA |
| `git -C /home/noob_master/hyper-relay ls-remote origin refs/tags/v<x.y.z>` | one line |

- [ ] **Step 14 (`after merge`): The owner updates and reloads (spec §7, 2; Releases, (3)).** The owner runs, in a
  shell, `claude plugin update hyper-relay@hyper-relay`, then `/reload-plugins` in the orchestrator's running session
  (or starts a new session).

| Run | PASS |
|---|---|
| `test -d /home/noob_master/.claude/plugins/cache/hyper-relay/hyper-relay/<x.y.z> && echo cached` | `cached` |
| `grep -c -F '## 1. The reviews start at once' /home/noob_master/.claude/plugins/cache/hyper-relay/hyper-relay/<x.y.z>/skills/orchestrating/reviewing.md` | `1` |
| `grep -c -F 'reviews done: acceptance N/M PASS' /home/noob_master/.claude/plugins/cache/hyper-relay/hyper-relay/<x.y.z>/skills/orchestrating/quartz.md` | `1` |
| `grep -c -F 'beside the acceptance check' /home/noob_master/.claude/plugins/cache/hyper-relay/hyper-relay/<x.y.z>/skills/requesting-code-review/SKILL.md` | `2` |

If the update says it is already at the latest version, the owner runs `claude plugin marketplace update hyper-relay`
and the update again. If a check still fails, stop and tell the owner; delete or uninstall nothing.

- [ ] **Step 15 (`after merge`, last): The SAT memory goes (spec §7, 3; D15, D16).** Only once Step 14 has passed,
  and once every running SAT session has run `/reload-plugins` or been restarted, so that none still loads the old
  `reviewing.md`. The folder is `/home/noob_master/.claude/projects/-home-noob-master-sat-pentraze-com/memory`
  (`<mem>` below), outside the repo: the orchestrator makes these edits with the owner's go-ahead, with the Edit tool
  for the three files.

1. `rm <mem>/code-review-alongside-acceptance.md`.
2. In `<mem>/MEMORY.md`, delete the one line that holds `code-review-alongside-acceptance` (line 4 when the spec was
   written).
3. In `<mem>/test-suite-cadence.md`, on its `Related:` line (line 15), delete `[[code-review-alongside-acceptance]], `
   (the link, its comma and the space after it), leaving the line's other links as they were.
4. In `<mem>/reviewer-checks-handback.md`, on line 11, delete ` (see [[code-review-alongside-acceptance]])` (with
   the space before it).

If a link does not read as quoted here, show the owner its line and edit it as they say.

| Run | PASS |
|---|---|
| `test -e /home/noob_master/.claude/projects/-home-noob-master-sat-pentraze-com/memory/code-review-alongside-acceptance.md \|\| echo gone` | `gone` |
| `grep -r -l -F 'code-review-alongside-acceptance' /home/noob_master/.claude/projects/-home-noob-master-sat-pentraze-com/memory` | nothing (exit 1) |
| `grep -n -F 'Related:' /home/noob_master/.claude/projects/-home-noob-master-sat-pentraze-com/memory/test-suite-cadence.md` | the `Related:` line without the link, its other links intact |
