# How much of a design investigation can a record preserve?

*Living research record, 26 December 2026*

A new contributor should be able to pick up a disputed question after the original discussion is gone. Can they explain why the team changed course, identify what remains undecided, and propose an observation that would change the next step?

We currently keep a short overview, organize the body by question, and put the reason for a revision beside the conclusion it changed. We compare options against explicit criteria. The strongest reason to keep revising this approach is a failure shared by all three formats we tried. Readers could understand a convincing account of an experiment even when it named the wrong tool.

The [update study](experiments/multi-generation.md) follows that error through successive writers. The [reading study](experiments/findability.md) asks what happens when a reader remembers only a symptom. Neither establishes which format will survive repeated updates best.

## What should survive beside a decision record?

The investigation began with a question about the purpose of an architecture decision record (ADR). A team may know which behavior it wants while still debating how to achieve it. It may build a prototype because one uncertainty is cheap to test. If only the implemented option survives in the record, a successor may mistake the order of trials for a ranking.

Keep accepted decisions in their existing records and link to them. For an open question, preserve the problem that raised it, the desired behavior, constraints, competing answers, and the evidence for and against each. When a position changes, explain what defeated the earlier argument, what survived, and what would warrant another look.

An early proposal tracked how far the writer had read in each source. That helps while the sources remain available. An update can lag behind the work, happen in another session, or arrive after the original material disappears. A reading position cannot recover the argument. This led to a stronger test. Give the record alone to a fresh reader and see what they can reconstruct. A separate check against surviving sources must still establish whether the account is accurate.

## How a proposed mechanism became a behavioral requirement

In the case study, a procedure paused for a reaction. On return, earlier choices had to be reconstructed by hand even during ordinary uninterrupted play. The first proposal was to rerun the selected action and everything it caused. Asking where that replay *had* to start exposed an assumption. Why require replay at all?

The desired behavior was that the same outside answers lead to the same observable questions, choices, corrections, state, and costs as execution from the original state. Saving the computation at the pause might achieve that too. The selected action remained a possible starting point if replay were used. Nobody had settled the boundary.

Restarting in another process was a useful way to expose missing information. Leading with that experiment made the investigation sound like a search for a save-file format. To check the introduction, remove the most memorable experiment. Can the reader still say what goes wrong in ordinary use and whose work a solution would simplify?

The same distinction matters for new constraints. Suppose a build could no longer transform authors' TypeScript. An update should reconsider which mechanisms remain feasible and what authors would have to write. It should retain the reason transformation was attractive and say whether the restriction actually applies. In this study the restriction was hypothetical.

## What the first readers taught us

In the reported pilot, one Astra 6.3 writer produced four successive samples. Seven independent GPT-6 Luna readings used those samples without the original discussion. Readers could distinguish a deterministic transition from having all the inputs needed to replay it. They also made mistakes about the outcome of a shield, which nested interruption caused which result, and whether proposals had been accepted.

Two samples attached the nested computation to Racket. The experiment used dquickts. A separate inkjs trial concerned local environments, and Racket was a precedent. None of the readers flagged the attribution. Correcting the name preserved the observation that a nested computation could resume with an external answer. The pilot material alone could neither reproduce the run precisely nor establish the cause of a particular game outcome.

One reader asked how small the replay boundary could be. At first this looked like independent discovery. The sample already named a candidate and said the boundary was open. The reader had picked up an existing question. Whether a reader can identify a *new* question remains open.

The pilot exposed particular errors. One writer produced every sample, so it gave no evidence about what a succession of independent writers would preserve. The next design paired fresh writers with readers who had no access to the original discussion. The aim was to learn whether a record prepared by a capable writer would also work for a reader with less context. The trials did not calibrate model ability.

## Would the original session resume in the same place?

When the original discussion is still available, show the draft to the session where the design was discussed. A fresh reader can tell you what the draft communicates. The original session can compare that reading with the discussion, including corrections and agreements the writer left implicit.

Ask a fresh reader first, without the discussion or any hints about the expected next step. “If you picked this up today, what would you take as settled, what would you ask first, and what would you do next?” Keep their answer separate until the original session has given its own account.

Try this prompt with the original session.

> Could someone resume our discussion from this document alone? What did we agree on, what did we only agree to explore, and where did we change our minds? Which reasons, objections or examples would a new reader miss? What was the last unanswered question? What would you do next, and what would be premature? Point to the passages that would send a new reader in the wrong direction.

In the battle example, two fresh readers correctly explained the failure and both proposed running the three-ray experiment next. The discussion had stopped one step earlier, at whether to include a build-time transformation in the comparison of approaches. The heading “The next experiment” had turned a future acceptance test into an apparent instruction to start work. After the opening named the pending question and placed the experiment after comparison, two new readers put the comparison first. This checks the handoff in that example. It does not establish completeness.

Check disagreements against the actual exchange when available. A returning session can introduce a new preference or misremember an agreement. Label new proposals, repair the record and try the question again with a fresh reader. If the original session is gone, use surviving sources and state what you could not check.

## Why keep the revision beside the question?

[Earlier work](prior-art.md) suggested two alternatives to putting history inside each question. ARA separates current understanding from the history of research. QOC and IBIS make relationships among issues, options, criteria, and arguments visible. The original plan was to pass each form through several writers, hold back reader questions, and compare the answers with the full history. A correction would test whether a writer repaired dependent claims.

The [comparison](experiments/multi-generation.md) used selected excerpts and a common final correction. It covered only part of one investigation. The records grew similar, and each format went through just one chain. Keeping the decisive objection close to the conclusion made it possible to follow the change without piecing together two accounts. That was the editorial reason for choosing a starting point. We retained the overview from the separate-history format and explicit comparisons from the criteria format.

The shared attribution error changed how we handle corrections. A correction may fix the tool name without repeating that the experiment ran across processes. Check each part against its own evidence before changing the scope of a result. A subsequent small program supported cross-process recovery. The full scenario remained untested.

## What can disappear even when every event survives?

One compressed account retained all the events in a fleeing example. It left readers to work out which calls had already returned. Here is the distinction the revision needed to show.

```text
Flee
  Move                         finished after an attack was declined
  Complete the command         finished, obligation discharged
  End the turn                 still active
    Ask about a separate effect
                               waiting for the answer here
```

One Luna reader of the earlier version returned to movement. Another, reading a version with a call tree and pseudocode, continued the end of the turn. The question admitted more than one interpretation and other wording changed too. The two readings show a possible loss during compression. They cannot tell us how often it occurs or isolate the effect of the diagram.

The useful editorial question is what the example once let the reader *do*. Replace a misleading diagram if necessary. Preserve the ability to draw the relevant inference.

| What readers might confuse | A compact explanation | Ask a fresh reader |
| --- | --- | --- |
| A past event and an active call | Show the pause and return path in a call tree. | Who receives the answer and what happens next? |
| A historical fact and current state | Show the same case before and after a change. | Which value stays fixed and which must be read again? |
| A result and its cause | Put each actor, outcome, and cost in the same row. | If the answer changes, who pays and what stops? |
| Two steps whose order matters | Put the adjacent operations in pseudocode. | What breaks if they trade places? |

The [outcome table trial](experiments/multi-generation.md#what-the-outcome-table-changed) checked the third distinction. The next test should change one branch in a record that already has a diagram. Give the revision to another reader and ask about both the changed branch and an unaffected neighbor.

## What should a link let the reader check?

A reader may want to inspect a rule at its first mention. Put the link there and retain enough of the rule to explain the inference. In the case study, a convenient 2024 reference supplied reading links. The analysis relied on version 5.2.1 of the System Reference Document and separate project rulings. Changing the reading site requires checking destinations. Changing the rules edition requires reconsidering the conclusions.

Close the links and read the example again. An early description said that another effect required a roll. The target had already failed the roll that caused it to flee. A separate weakening effect, introduced for the test, prompted a later roll at the end of the turn. The engine processed that answer against the completed command and rejected it. Only a check against the test code exposed why the second question existed and why the answer failed.

Name artificial conditions when introducing them. Check whether a reader can say who asked each question, which event the answer belongs to, what has finished, and where actual behavior departs from the expected result. Check summaries against primary material whenever it survives.

## How will someone find a missing reaction?

"Why did Hellish Rebuke disappear?", "Who checks visibility?", and "Would a log help?" all lead to one argument. A log cannot recover an answer nobody requested. In the [selective reading trial](experiments/findability.md), a reader received 3,070 words including the index and missed that argument in a document of 4,009 words excluding the index. The reader claimed the example was absent. After a heading named the reaction, visibility, and the log, both new readers found the argument. One still proposed testing a different scene.

Use a symptom or example name alongside the underlying question. If the explanation and its limit live in different sections, point to both near the start. Try following the headings in the reader's terms, then apply the conclusion. If that fails, search the text by name and synonym before declaring an omission. Repair the route if the argument exists. Consult the sources if the argument itself is missing. The trial did not test that search fallback.

## How should an update account for omissions?

A polished draft can hide an omission because nothing in the draft reminds the editor to look for it. Start with the supplied evidence. On an update, include the previous record and its unresolved warnings. Even a brief suggestion to try something deserves a check if its purpose is clear and losing it would change the investigation.

1. Locate each consequential question, proposal, objection, revision, and observation in the new account. Check its meaning, status, grounds, and limits. A name alone preserves little.
2. Restore missing explanations where readers need them. If that is impossible, leave a separate `WARNING` at the end for each independently recoverable gap. State the idea, why it mattered, how far it got, what is missing, and what would resolve the gap.
3. Recheck the affected passages against the sources. Carry unresolved warnings forward once. When closing one, point to the restored explanation or give the reason for deliberate exclusion. Repeated evidence alone cannot promote a proposal to a decision.
4. Finish when every omission found in this review has an explanation or a warning. Report remaining warnings and the limits of source coverage. A review cannot account for material already lost before it began.

An untested proposal can be fully documented. Its warning can close once the reader can recover its motive and open question. A rejected proposal can still need a warning if its decisive objection disappeared. Repetition and incidental mentions rarely warrant separate entries.

The case study kept separate warnings about trying the Effect library, understanding an analogy with algebraic effects, and deciding whether procedures could read state directly. A library example could settle the first while leaving the other two untouched. Apply that test even to warnings inherited as a group. That review covered selected passages about procedure design and state access. It established no completeness claim for the whole project.

## What evidence would change the method?

The next priority is another independent update using the revised instructions. Check whether the objection to a mandatory replay boundary survives alongside the corrected example. If writers preserve the current conclusion but repeatedly lose its cause, compare a separate history again on the same material. If readers recover the argument yet choose an irrelevant experiment, ask them what competing explanations their proposed test could distinguish.

A stronger transfer test would use an unrelated investigation and a question absent from the record. The [initial transfer exercises](experiments/multi-generation.md#how-far-did-the-result-transfer) give little evidence about either. Until those tests exist, this is a working editorial method with known failure cases.
