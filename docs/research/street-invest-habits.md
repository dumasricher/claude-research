# How the researcher already works: evidence from street-invest

Answers [#2](https://github.com/dumasricher/claude-research/issues/2). Source: [dumasricher/street-invest](https://github.com/dumasricher/street-invest), read on 2026-12-26: all 46 commits on every branch (2026-11-15 to 2026-12-19), deleted files, 3 issues and 6 PRs. Nothing was run. Estimates are left out on purpose.

## Short answer

The researcher already has most of a workflow: issue-sized design specs, a glossary, an append-only specification ledger, numbered R scripts with `stopifnot` checks, and LaTeX that inputs generated tables. v1 should keep these forms. The gaps are:

1. The ledger records what was run better than **why a design was chosen**.
2. **No review is recorded** on any PR.
3. **Numbers and caveats** move by hand from output to outline to paper.

**Limit of the evidence.** 37 of 46 commits carry an AI co-author line (36 Claude, 1 Copilot). The history shows what the researcher asked for, accepted and kept, not who first proposed it. Chat sessions and local reviews are not visible.

## 1. How design decisions were recorded

**What the evidence shows**

- **Several records, each added when needed.**

  | Record | Holds | Added |
  |---|---|---|
  | [`analysis/spec-ledger.md`](https://github.com/dumasricher/street-invest/blob/59cabe8/analysis/spec-ledger.md) | every specification run | [`5f65811`](https://github.com/dumasricher/street-invest/commit/5f65811) |
  | [`docs/handoffs/2026-11-28-research-state.md`](https://github.com/dumasricher/street-invest/blob/59cabe8/docs/handoffs/2026-11-28-research-state.md) | state, open threads, project rules | [`8bcc87c`](https://github.com/dumasricher/street-invest/commit/8bcc87c) |
  | [`GLOSSARY.md`](https://github.com/dumasricher/street-invest/blob/59cabe8/GLOSSARY.md) | terms, with words to avoid | [`78f841a`](https://github.com/dumasricher/street-invest/commit/78f841a) |
  | [issue #5](https://github.com/dumasricher/street-invest/issues/5), [issue #7](https://github.com/dumasricher/street-invest/issues/7), [issue #9](https://github.com/dumasricher/street-invest/issues/9) | problem, solution, user stories, decisions, tests, out of scope | from 2026-12-02 |

  The setup planned for `docs/adr/` ([`a1b1f14`](https://github.com/dumasricher/street-invest/commit/a1b1f14)), but no ADR was ever committed.
- **The ledger was used.** It has 54 rows: 47 `kept`, 5 `dropped`, 1 `failed`, 1 `pre-registered`. It includes a run the researcher stopped and a specification that diverged.
- **"Why" is often thin.** Eleven rows give "user-requested" as all or part of the reason.
- **The largest design change has no recorded reason.** [PR #6](https://github.com/dumasricher/street-invest/pull/6) added a second matching method that passed two of three pre-set checks, and kept the first method as headline. On 2026-12-16 the second became the only method. The ledger row calls this a "scope decision (user)" and says what was removed, not why ([`99a5498`](https://github.com/dumasricher/street-invest/commit/99a5498)). The original proposal had planned the second method ([`text/project_proposal.tex`](https://github.com/dumasricher/street-invest/blob/8bcc87c/text/project_proposal.tex)), which may be the reason; that is a guess.
- **An issue-sized design was closed without a reason.** [issue #9](https://github.com/dumasricher/street-invest/issues/9) was opened and closed as "not planned" about 100 minutes later, with no comment.
- **Pre-registration was adopted and obeyed.** For [issue #7](https://github.com/dumasricher/street-invest/issues/7), the keep/drop rule was committed ([`888e930`](https://github.com/dumasricher/street-invest/commit/888e930)) before the run; a script applied it; the variant failed one of four criteria and was dropped ([`0e9e9d2`](https://github.com/dumasricher/street-invest/commit/0e9e9d2), [PR #8](https://github.com/dumasricher/street-invest/pull/8)). The rule excluded the pre-trend p-value from the decision, so that the design was not selected on it.

**What I infer**

- The researcher will use a decision record when it is part of running something. A separate ADR folder went unused.
- `kept` is ambiguous. It covers rows with rejected pre-trends, and rows for designs later removed. "Ran and valid", "in the paper" and "superseded" are different states.

## 2. R organisation and conventions

**What the evidence shows**

- **Layout:** `data/` (fetch, clean, build), `data/raw/` (Git LFS and checksums), `data/processed/` and `analysis/output/` (git-ignored), numbered `analysis/NN_name.R`, `figures/`, `tables/`, `text/`.
- **Cleaning happens only in `data/`.** This is written in the project's own [`.claude/skills/data-analysis/SKILL.md`](https://github.com/dumasricher/street-invest/blob/59cabe8/.claude/skills/data-analysis/SKILL.md), adapted from Pedro Sant'Anna's MIT-licensed skill ([`43e0e3c`](https://github.com/dumasricher/street-invest/commit/43e0e3c)).
- **Script shape**, for example [`analysis/04_matched_es_addresses.R`](https://github.com/dumasricher/street-invest/blob/f099171/analysis/04_matched_es_addresses.R): a header giving design, run command, inputs and outputs; `suppressPackageStartupMessages(library())`; one `set.seed(YYYYMMDD)`; all settings at the top; `# ---- Section ----` headers; paths from the repo root; an `.rds` of results.
- **Packages:** `fixest` (Sun-Abraham), `MatchIt`, `data.table`, `sf`, `ggplot2`, `kableExtra`. The skill says to ask before installing one.
- **Checks are inline `stopifnot` calls**, not a test suite: unique keys, no missing values, expected counts, and hand-coded estimators compared with `fixest`. Two standalone check scripts existed for a time, one of which confirmed that the headline still reproduced ([`analysis/checks/check_headline_ps.R`](https://github.com/dumasricher/street-invest/blob/8da3f0c/analysis/checks/check_headline_ps.R)).
- **Inference suits few treated clusters:** wild cluster bootstrap and uniform bands sit beside clustered standard errors.

## 3. LaTeX organisation and conventions

**What the evidence shows**, from [`text/paper.tex`](https://github.com/dumasricher/street-invest/blob/f099171/text/paper.tex) and [`figures/fig_style.R`](https://github.com/dumasricher/street-invest/blob/f099171/figures/fig_style.R)

- Tables are `booktabs` fragments written by R and read with `\input{\tabpath/...}`. Captions, labels and notes (`\exhibitnotes`) stay in LaTeX.
- Figures are vector PDFs drawn at printed size in the paper's font, with no title inside the figure.
- `biblatex` with the `bibtex` backend, `cleveref`, and `latexmk -pdf` run from `text/`.
- The paper began as an outline in which one bullet is one paragraph, tagged with exhibits still to build and with items from Kremer's writing checklist ([`text/main.tex`](https://github.com/dumasricher/street-invest/blob/99a5498/text/main.tex)).
- **Estimates in the text and figure notes are typed by hand.** The outline called for a main results table; the draft has none.

## 4. How work was reviewed

**What the evidence shows**

- All six PRs have no reviews and no comments, and were merged 12 to 98 seconds after opening. Their bodies became detailed records: caveats, evidence, how to reproduce, and in [PR #8](https://github.com/dumasricher/street-invest/pull/8) the risk of merging.
- Much work went straight to `main`. The handoff note states this as the rule at that time.
- The first saved prompt asked the agent not to fix problems silently, to ask first, and to review everything at the end ([`59cabe8`](https://github.com/dumasricher/street-invest/commit/59cabe8) removed the file).
- The visible checking is automated or numerical: assertions, reproduction of earlier results, seed stability and balance.

**What I infer**

- Review happened, if at all, in chat before the commit. A PR is a summary here, not a review gate. A review skill that waits for a PR would come too late.

## 5. What went wrong or was redone

| What happened | Evidence | Lesson |
|---|---|---|
| The first data build was substantially rewritten the next day: matching rules, length checks, manual-review flags | [`f88f874`](https://github.com/dumasricher/street-invest/commit/f88f874), [`6d987ff`](https://github.com/dumasricher/street-invest/commit/6d987ff) | Agree on matching rules and failure cases before coding |
| Large raw data, `.DS_Store` and LaTeX build files were committed, then cleaned up | [`c03d601`](https://github.com/dumasricher/street-invest/commit/c03d601), [`cdf625f`](https://github.com/dumasricher/street-invest/commit/cdf625f), [`f099171`](https://github.com/dumasricher/street-invest/commit/f099171) | Set ignore and LFS rules at setup |
| Unit and design moved from segment rings, to matched sites, to matched addresses; earlier scripts were deleted | [`5f65811`](https://github.com/dumasricher/street-invest/commit/5f65811), [`5c86e89`](https://github.com/dumasricher/street-invest/commit/5c86e89), [`324395b`](https://github.com/dumasricher/street-invest/commit/324395b), [`99a5498`](https://github.com/dumasricher/street-invest/commit/99a5498) | Settle unit, comparison group and estimand first; expect some iteration anyway |
| A long estimation run was stopped after about 30 minutes and its code removed | ledger, 2026-11-26 `failed` row | Try a small run first |
| A variant for a second treatment type was built, failed all its checks and was dropped | [`67d99e8`](https://github.com/dumasricher/street-invest/commit/67d99e8) | Check the number of treated units before building |
| 50 of 54 ledger rows cite a `-dirty` commit, so the exact code is not recoverable from the hash | ledger | Commit, then run |
| Line references go stale; one past row was edited to fix one, despite the "never edit" rule | [`c128696`](https://github.com/dumasricher/street-invest/commit/c128696) | Cite script and arguments, not line numbers |
| Bootstrap and event-study code was copied across three scripts; [issue #9](https://github.com/dumasricher/street-invest/issues/9) proposed sharing it | [`analysis/03_matched_did_sites.R`](https://github.com/dumasricher/street-invest/blob/8da3f0c/analysis/03_matched_did_sites.R) | Share estimator code on second use |
| Comments still point to deleted scripts, and the run order is 06, 04, 05 | [`README.md`](https://github.com/dumasricher/street-invest/blob/f099171/README.md), script 04 ("as in 01") | Check references after deletions |
| The outline said to explain remaining covariate imbalance and to add a second-seed check. The draft shows the balance table, but its text covers neither | [`text/main.tex`](https://github.com/dumasricher/street-invest/blob/99a5498/text/main.tex), [`text/paper.tex`](https://github.com/dumasricher/street-invest/blob/f099171/text/paper.tex) | Check the draft against the outline and ledger |
| The ledger, glossary and agent files left the tracked repo when it became a replication package | [`f099171`](https://github.com/dumasricher/street-invest/commit/f099171) | Decide early where working records live |

## 6. Implications for v1 (recommendations)

**Design skill**
- Produce one short decision entry: question, options, choice, **the reason in the researcher's words**, and what would change their mind. Ask when the reason is missing; never fill it in.
- Cover unit, treatment, comparison group, estimand, number of treated clusters and threats before any code.
- Offer a pre-set decision rule when comparing variants. If the choice later departs from the rule, ask for a reason and record it.
- Keep the [issue #7](https://github.com/dumasricher/street-invest/issues/7) structure, but shorter: [issue #9](https://github.com/dumasricher/street-invest/issues/9) ran to 45 user stories and was dropped.

**Estimation code skill**
- Follow the script shape and layout above, and the existing skill's pre-flight report.
- Keep the ledger, with three changes: run from a clean commit, cite arguments instead of lines, and separate run status from use in the paper.
- Write key estimates to a file LaTeX can input, so text and notes cannot drift.
- Never silently fix a data problem: stop and ask.

**Review skill**
- Run on local changes, before the commit or PR.
- Check three things: code against the recorded design; paper against output (numbers, sample sizes, notes); paper against ledger and outline (dropped caveats, alternatives tried but not mentioned).
- Report findings; the researcher decides.

**Setup skill**
- Write ignore and LFS rules, the glossary and the ledger. Ask whether working records stay tracked once the repo becomes a replication package.

## Open questions for the researcher

1. Why did the second matching method become the headline? The answer would make a good test case for the design skill.
2. Did they review code or drafts outside GitHub, and how?
3. Were the ledger and glossary useful to them directly, or mainly to the agent?
