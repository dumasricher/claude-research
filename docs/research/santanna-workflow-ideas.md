# Ideas worth adapting from Sant'Anna's workflow

Research for [issue #4](https://github.com/dumasricher/claude-research/issues/4). Source: [`pedrohcgs/claude-code-my-workflow`][repo] at commit `fe70774` (7 November 2026). The files were read; nothing was run, so nothing here is evidence that a mechanism works in practice.

**Facts** describe what the files say and are linked. **Judgment** is marked as such: the adapt / later / skip labels are recommendations for the researcher to accept or reject, not decisions.

## Short answer

*Judgment.* The useful parts are small and mostly portable: habits and output formats that fit in a few lines of a skill. The heavy parts are the scoring, looping and bookkeeping around them.

- **Adapt:** a one-question-at-a-time design interview, decision records, a look at the data before coding, a log of every specification run, a read-only R reviewer, "what would change my mind" on every major concern, silent-error debugging, and returning design choices to the researcher.
- **Later:** specification grids, checking paper numbers against output, citation checking, and a multi-critic lesson review.
- **Skip:** simulated journals and editors, numeric scores, review loops, hooks and commit gates.

**The main gap:** the repo deliberately has no design-specific advice. An [owner ruling][ruling] bars text telling users how to use RD, synthetic control, IV, event studies or matching, extending an earlier veto on unvetted difference-in-differences content, until he has vetted it. v1 would have to get that guidance from elsewhere, such as method papers and package documentation.

## Research design

| Mechanism | What it does (fact) | Why it may help (judgment) | Depends on (fact) | Suggestion |
|---|---|---|---|---|
| Design interview | [`interview-me`][interview] asks one or two questions at a time on puzzle, theory, data, identification, expected results and contribution, then writes a specification. | Draws out the researcher's reasoning first. | A `quality_reports/` folder; citation checking if papers are cited. | **Adapt**, with changes below |
| Decision record | When there were real alternatives, [the interview][interview-adr] also saves the problem, options, choice, rationale, consequences and why the others lost ([template][adr]). | Most direct fit with "the researcher decides and understands why". | One template. | **Adapt** |
| Escalation rule | [`credible-claims`][credible] sends back to the researcher anything that changes the economic object, identifying assumptions, inference or reporting language. | States the package's main principle in one testable sentence. | Nothing. | **Adapt** |
| Research brief | The [same skill][brief] lists the target, what counts as done, prohibited substitutions and known failure modes before delegated work. | Stops an agent from quietly changing the estimand or sample. | Nothing. | **Adapt** as a few lines in the design document |
| Specification grid | [`challenge`][challenge] lists defensible alternatives before running any, separates choices that change the estimand, runs the grid and reports which choice moves the result. | Listing choices early is useful; the full grid is a separate project. | A working baseline and compute time. | **Adapt** the list; grid **later** |
| Sensitivity statistics | A [reference file][sensitivity] covers E-values, Cinelli-Hazlett and Oster, and says never to reimplement them. | Good format: question, what to report, what to watch for. | R or Stata packages. | **Later** |
| Preregistration | [`preregister`][prereg] drafts registry documents and refuses input that already contains results. | Little use for observational work already under way. | A template; the specification. | **Later** |

*Judgment on the interview.* It needs two changes for this package. It tells Claude to be ["curious, not prescriptive"][interview-style], so it does not explain or recommend. It asks for the source of variation and the biggest threat, but not why the chosen design beats the alternatives. v1 could, for each choice, set out the options and what each assumes, recommend one, ask the researcher to decide and give the reason, and only then record it.

## Estimation code in R

| Mechanism | What it does (fact) | Why it may help (judgment) | Depends on (fact) | Suggestion |
|---|---|---|---|---|
| Pre-flight report | [`data-analysis`][preflight] reports variables, rows, types, missingness, its reading of the task and a plan before writing code. | Catches invented variable names and misread tasks. | Two rule files. | **Adapt**, and compare the plan with the design document |
| Specification log | [One row per specification run][ledger], including dropped and failed ones, with commit, sample and reason. Rows are never edited. | An honest answer to "what else did you try?" | A shell snippet; a [commit check][hygiene] protects old rows. | **Adapt** as a plain file, without the commit check |
| Silent-error debugging | [`diagnose`][diagnose] states expected and actual values, reproduces, shrinks, lists causes, then fixes. Its [cause list][suspects] covers merges, missing values, clustering, weights and bad controls. | Wrong numbers often raise no error. | Optional subagents and several sibling skills. | **Adapt** the list and [one-line guards][guards]; full skill **later** |
| R conventions | [Rules][rconv] on seeds, relative paths, numerical care and explicit `na.rm`. | Useful starting list. | Slide-specific rules and a personal palette. | **Adapt** selectively |
| Full analysis pipeline | The [rest of `data-analysis`][pipeline] goes from exploration to regressions and tables. It tells Claude to cluster "at the appropriate level (document why)". | Leaves design choices to the agent. | R reviewer, conventions, folder layout. | **Skip** the pipeline; code only what the design document says |

## Review

| Mechanism | What it does (fact) | Why it may help (judgment) | Depends on (fact) | Suggestion |
|---|---|---|---|---|
| R code reviewer | [`r-reviewer`][rrev] has read-only tools, 11 categories, and a severity and fix for each issue. | A separate reader that cannot edit is simple and safe. | The conventions file; a [JSON findings format][rrev-json]. | **Adapt**, much shorter |
| Methods reviewer | [`methods-referee`][mref] checks [sign, magnitude, clustering and sample][sanity] first, and must say ["what would change my mind"][wwcmm] on every major concern. | Turns criticism into a specific request. | Journal profile and assigned persona; scores and weights. | **Adapt** the checks and the rule; drop the rest |
| Assumption and code-theory checks | [`domain-reviewer`][dom] asks whether assumptions are stated and sufficient, and [whether code matches the stated method][dom4]. | Links design, code and paper. | Written mainly for lecture slides. | **Adapt** the questions |
| Paper-to-code tracing | [Cross-artifact review][cross] follows a table back to its output and script. | Reviewing the text alone misses code errors. | Detectable `\input` paths or source comments. | **Adapt** as an instruction |
| Checking findings | [`adjudicate-review`][adj] treats each finding as a hypothesis, marked confirmed, refuted or downgraded with evidence. | Protects correct work from confident mistakes. | Nothing essential. | **Adapt** in a few lines |
| Untrusted manuscript text | Reviewers [report instructions found in a paper][inject] and never follow them. | One sentence of cheap protection. | Nothing. | **Adapt** |
| Number audit | [`audit-reproducibility`][audit] compares paper numbers with output and does [not presume which side is right][oracle]. | Valuable near submission. | A tolerance file; optional claim registry, hook and log. | **Later**; fits replication work |
| Citation check | [`verify-claims`][verify] gives a fresh agent the claims and sources but not the draft. | The independence idea is good. | Web access and a verifier agent. | **Later**; fits literature work |
| Simulated journal | [`review-paper --peer`][peer] runs an editor and two referees with assigned personas. | Costly, and its verdict invites false confidence. | Three agents, journal profiles, schemas. | **Skip** |
| Critic-fixer loop | [`--adversarial`][loop] repeats review and approved edits for up to five rounds. | Aims at the critic's sign-off, not the researcher's understanding. | Loop rules and a findings schema. | **Skip** |

*Judgment on two details not to copy as they stand:*

- By default, the number audit accepts a point estimate within [0.01 in absolute terms][tol]. That is meaningless without the outcome's units; the precision printed in the paper is a better standard.
- The [inference rule][infer] recommends R packages `wildrwolf` and `fwildclusterboot`. Both were [archived][cran-w] [from CRAN][cran-f] on 29 May 2024, so any package advice needs a fresh check.

## Lessons and self-improvement

This part of v1 is still open, so these are inputs only.

- **Fact:** [`/learn`][learn] turns a discovery into a new skill in the current project. [`/promote-memory`][promote] has five agents vote on moving local notes into a shared file. The researcher [must approve][approve] even a unanimous vote. No step in either skill sends a lesson from one project's repo to another.
- **Adapt (judgment):** the [five-question filter][gate] (durable, non-obvious, stable, specific, not already captured), a short "why" and "how to apply" for each lesson, and approval before any change. Near its size cap, the shared file must [name an entry to remove][cap]; that is a useful guard against bloat.
- **Later:** the five-agent vote. One reader can apply the same questions.
- **Skip:** creating a new skill per lesson. It would grow the package quickly, whereas the goal here is to improve existing skills.

## What makes the original heavy

Facts, at the pinned commit:

- It has 62 skills, 18 agents, 37 rule files, 16 reference files and 9 hook files under [`.claude/`][claude-dir]. It also serves slides, teaching, grants and R packages.
- Its files lean on each other. `review-paper` alone is about 3,900 words, and its journal mode adds the editor and two referees (about 6,500 words) and journal profiles (about 2,500).
- Scores drive the process: a [script][gates] sets a threshold of 80 to commit, and [review loops][orch] run until two rounds find nothing new.
- It is a whole-repo template. Its [settings][settings] pre-approve all shell commands and edits, with a list of exceptions. An installed skills package should not bring that along (judgment).
- It acknowledges the cost: its protocol quotes an outside reviewer saying it ["treats too many exploratory and collaborative states like release engineering"][heavy], and now asks for minimal ceremony in exploratory work.

## Licence

**Facts**

- The repo is under the [MIT License][lic], "Copyright (c) 2026 Pedro H. C. Sant'Anna". Copying and changing are allowed. The copyright and permission notice must be included in "all copies or substantial portions".
- Some files credit others. The editor, both referees and the journal profiles are [adapted from Hugo Sant'Anna's `clo-author`][mref-credit] "with permission"; `diagnose` [adapts `mattpocock/skills`][diag-credit]; `promote-memory` [adapts Chris Blattman's work][blattman]. All three source repos now carry MIT licences: [clo-author][lic-clo], [mattpocock/skills][lic-mp], [claudeblattman][lic-cb].

**Judgment, not legal advice**

- For copied or closely adapted text, keep the full MIT notice with the right copyright line, and say which file and commit it came from and that it was changed. For the referee text, include Hugo Sant'Anna's notice too.
- Put that notice inside each skill folder that uses the text, since a root-level file may not travel with an installed skill. [Issue #3](https://github.com/dumasricher/claude-research/issues/3) covers what the installer copies.
- Ideas rewritten from scratch probably need no notice, but a credit line is fair and matches this project's rule. Rewriting is also the simplest route, because most useful parts are only a few lines.

## A possible minimal set

If the researcher agrees with the labels above, v1 needs only:

1. a **design** skill that explains options, asks for a choice and a reason, and writes a design document with decision records;
2. an **estimation** skill that inspects the data, codes only the agreed design, stops on any design change and logs each specification;
3. a **review** skill with two read-only reviewers, one for R code and one for methods, reporting evidence and "what would change my mind", with no scores.

Questions left for the researcher:

- Should the design skill recommend an option before or after hearing the researcher's own reasoning? Asking first tests understanding better.
- Should the specification log cover every run, or only those after the design is agreed?
- Which sources should supply the design-specific advice missing here?

[repo]: https://github.com/pedrohcgs/claude-code-my-workflow/tree/fe7077463c06e6d1572bb6c13d1b00525a4ff28e
[ruling]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/meta-governance.md#L62-L87
[interview]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/interview-me/SKILL.md#L16-L48
[interview-adr]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/interview-me/SKILL.md#L125-L129
[interview-style]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/interview-me/SKILL.md#L133-L138
[adr]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/templates/decision-record.md
[credible]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/credible-claims/SKILL.md#L14-L17
[brief]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/credible-claims/SKILL.md#L19-L27
[challenge]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/challenge/SKILL.md#L37-L82
[sensitivity]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/challenge/references/sensitivity-statistics.md
[prereg]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/preregister/SKILL.md#L31-L49
[preflight]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/data-analysis/SKILL.md#L29-L53
[ledger]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/data-analysis/SKILL.md#L81-L105
[hygiene]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/data-analysis/SKILL.md#L85
[pipeline]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/data-analysis/SKILL.md#L62-L132
[diagnose]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/diagnose/SKILL.md#L28-L114
[suspects]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/diagnose/SKILL.md#L57-L69
[guards]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/diagnose/SKILL.md#L100-L112
[diag-credit]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/diagnose/SKILL.md#L11
[rconv]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/r-code-conventions.md
[rrev]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/r-reviewer.md#L1-L126
[rrev-json]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/r-reviewer.md#L188-L190
[mref]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/methods-referee.md
[mref-credit]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/methods-referee.md#L9-L11
[sanity]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/methods-referee.md#L104-L112
[wwcmm]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/methods-referee.md#L144-L150
[inject]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/methods-referee.md#L17
[dom]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/domain-reviewer.md#L63-L72
[dom4]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/agents/domain-reviewer.md#L107-L115
[cross]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/cross-artifact-review.md#L8-L21
[adj]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/adjudicate-review/SKILL.md#L10-L47
[audit]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/audit-reproducibility/SKILL.md
[oracle]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/audit-reproducibility/SKILL.md#L141
[tol]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/audit-reproducibility/SKILL.md#L116-L126
[verify]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/verify-claims/SKILL.md#L67-L75
[peer]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/review-paper/SKILL.md#L45-L55
[loop]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/review-paper/SKILL.md#L251-L300
[infer]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/inference-robustness.md#L12-L29
[learn]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/learn/SKILL.md#L31-L113
[promote]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/promote-memory/SKILL.md#L40-L71
[cap]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/promote-memory/SKILL.md#L120
[approve]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/promote-memory/SKILL.md#L122-L126
[gate]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/promote-memory/SKILL.md#L163-L175
[blattman]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/skills/promote-memory/SKILL.md#L12-L16
[claude-dir]: https://github.com/pedrohcgs/claude-code-my-workflow/tree/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude
[gates]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/quality-gates.md#L10-L20
[orch]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/orchestrator-protocol.md#L38-L64
[heavy]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/rules/orchestrator-protocol.md#L14-L30
[settings]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/.claude/settings.json#L3-L13
[lic]: https://github.com/pedrohcgs/claude-code-my-workflow/blob/fe7077463c06e6d1572bb6c13d1b00525a4ff28e/LICENSE
[lic-clo]: https://github.com/hugosantanna/clo-author/blob/142c9f7d5e7199cd099039aa3c91732bafad8945/LICENSE
[lic-mp]: https://github.com/mattpocock/skills/blob/688f28b1fffc493a91d0d92f4a41ec1a8a853194/LICENSE
[lic-cb]: https://github.com/chrisblattman/claudeblattman/blob/6eabccbfc4555919f799a20333cbe6928cf3cec4/LICENSE
[cran-w]: https://cran.r-project.org/package=wildrwolf
[cran-f]: https://cran.r-project.org/package=fwildclusterboot
