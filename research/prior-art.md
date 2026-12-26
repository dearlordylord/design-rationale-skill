# What earlier work contributes to a design rationale

Why did the team build this option first? A working prototype alone cannot tell us whether the team preferred the design or wanted a quick way to test a question. That distinction shaped both the [research method](methodology.md) and the [comparison of three ways to organize a record](experiments/multi-generation.md).

## Why preserve the reason for a trial?

In [An Empirical Evaluation of Design Rationale Documents](https://chi1996.acm.org/proceedings/papers/Karsenty/lk_txt.html) (1996), designers developed one of three alternatives to test an idea quickly. Later, only that alternative had drawings to show. Some designers asked why. The people observing the project knew the reason, but the rationale omitted it.

A record can list all three options and still invite the wrong inference. For a trial, keep the question that motivated it, the reason for trying that option first, the result, and what remains open. If the team later chooses the same option, give the grounds for that choice separately.

## How should a reader compare alternatives?

[Issues as Elements of Information Systems](https://www.escholarship.org/content/qt5cj786v8/qt5cj786v8.pdf) (1970) describes the Issue-Based Information System (IBIS). An issue can attract different positions and arguments for or against them. A useful question for an editor is whether a reader can still recover the objection that prompted a change of position. The latest conclusion alone rarely explains why an earlier position made sense.

[Questions, Options, and Criteria: Elements of Design Space Analysis](https://www.tandfonline.com/doi/abs/10.1080/07370024.1991.9667168) (1991) makes the criteria for assessing options explicit. In QOC, a question identifies the design issue, options supply possible answers, and criteria let readers compare those answers. For example, two recovery mechanisms might both preserve observable behavior yet impose different costs on procedure authors.

The third format in our comparison borrowed these relationships. We also asked writers to preserve the order of revisions and the evidence behind them. The trial did not assess a complete IBIS or QOC implementation.

## Where should the history live?

The [Agent-Native Research Artifact (ARA) Research Manager](https://github.com/ARA-Labs/Agent-Native-Research-Artifact/blob/e52a925e9d03b4ada3008653e72f99b04116fca2/skills/research-manager/SKILL.md) separates the current account of the research from the trace of how it developed. This lets a reader consult the current claims without reading through superseded versions. It inspired our second format. We wanted to know whether a reader could also recover the reason for a change when the two accounts were separate.

Our working format puts a short overview first and keeps the decisive revision beside the question it changed. The tradeoff is more history in the reader's path. The [selective reading trial](experiments/findability.md) examined how a reader finds one argument in a longer record. It did not compare those two ways of storing history.

## What belongs in existing project records?

[Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011) describes an architecture decision record (ADR) with context, a decision, its status, and consequences. An ADR can preserve why a team chose a design and show when a later decision superseded it. Link to that record when a question reaches a decision. A rationale can stay open while evidence accumulates, even if the team never adopts any of the options.

[Project Memory Skill](https://github.com/tasuku-9/project-memory-skill/blob/de8a47d555105eccfafa1e2f050f43c8de2d48ce/SKILL.md) separates hypotheses, evidence, decisions and current knowledge. Its distinction between capturing a claim and promoting it matters when a team agrees to investigate an option. That agreement leaves adoption open.

[MCTS-Mem](https://github.com/mbbill/MCTS-Mem/blob/6159557c361e4b2ac87152a143b3069db5428ce1/skills/mcts-mem-use/SKILL.md) records alternatives and reasons for replacing a decision. Its [linter](https://github.com/mbbill/MCTS-Mem/blob/6159557c361e4b2ac87152a143b3069db5428ce1/src/lint.js) can detect missing structure. A well-formed record can still attribute an experiment to the wrong tool. Checking that requires the original evidence.

A separate project, [Project Memory](https://github.com/SpillwaveSolutions/project-memory), organizes project facts, bug fixes, architecture decisions, and work history. Those records help answer what happened and where to find the result. A rationale can draw on them to answer a narrower question. Which observation would make a discarded approach worth another look?

These are comparisons of published descriptions. The study did not install or evaluate the other skills. Its results concern the records its own writers produced.
