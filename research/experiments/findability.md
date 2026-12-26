# Can a reader find the explanation from a symptom?

A reader looking for a missing reaction opened 16 of 22 sections and reported that the document never discussed the example. The explanation was in an unopened section called "A missing question and a missing answer." Naming the example in the heading helped both readers in a follow-up find the distinction. Only one applied it to the right test.

## What counted as a useful answer?

The study used one snapshot of a design rationale about resuming interrupted procedures. It set the following criteria before collecting answers. Each question tested a different way that a plausible explanation could lead to a bad next step.

| Question in the reader's terms | What an answer needed to recover |
| --- | --- |
| Why did the engine reject a successful roll after fleeing? | Identify the stale request, the separate effect being resolved, and where to resume. Explain why two matching runs can both be wrong and what restarting tests. |
| Did restoring two outcomes settle the nested Counterspell case? | Distinguish the small program from the proposed scenario. Derive three branches, identify who spends each resource, preserve prior damage, and handle invalid input. |
| Would logging an entire action fix a missing Hellish Rebuke reaction? | Distinguish a question never asked from a lost answer. Identify who needs visibility, whether the replay boundary was chosen, and how to test a new damage source against expected behavior. |

Selective reading counted as sufficient for a question only if **both** readers received less text than the full document, preserved the essential conclusions, and introduced no consequential distortion. The assessment distinguished leaving a fact out from asserting something false. Full readings gave a comparison for difficulty. The expected behavior supplied the standard for correctness.

## What the readers received

Each question went to fresh Luna and Terra model sessions in two conditions. Full readers received the entire text in parts. Selective readers saw the task and a numbered list of section headings. They could request any sections. External links were unavailable. Readers had a target of 220 words and were asked to separate their proposals from the record and disclose gaps.

The main series produced 12 answers, one per question, model, and condition. Two fresh selective readers then received the third question with one heading changed. The study discarded and repeated deliveries with missing middle passages and incomplete full readings. In repeated full readings Luna saw the question after the text and Terra before it. For the fleeing question, selective Luna could request up to seven sections per batch with unlimited batches.

The table counts whitespace-separated words delivered from the original Russian text, including any index and repeated passages. The headings and prompts here are English adaptations. The full text excluded the list of link destinations. The figures measure how much text the readers received. They tell us nothing about attention, time, token charges, or how long a person would take.

| Question | Luna full | Luna selective | Terra full | Terra selective |
| --- | ---: | ---: | ---: | ---: |
| Fleeing | 4,009 | 4,119 | 4,009 | 2,857 |
| Counterspell | 4,009 | 1,633 | 4,009 | 1,213 |
| Hellish Rebuke | 4,009 | 3,070 | 4,009 | 3,699 |
| Hellish Rebuke with revised heading | No run | 2,069 | No run | 2,723 |

## Where selective reading paid off

**Fleeing failed the volume criterion.** All four readers located the rejection. The engine retried an expired command while an end-of-turn procedure awaited an answer about a separate effect. Both selective readers explained why matching runs could repeat the same mistake. Luna skipped only the introduction. The index cost more words than that saved.

**Counterspell met the criterion.** Both selective readers recovered the [three outcomes and resource costs](multi-generation.md#what-the-outcome-table-changed), the first 14 points of damage, and the retry after invalid input. Both recognized that the small program left the full scenario untested. Full-text Luna omitted the damage total and explicit reaction costs. One pair of answers gives little reason to expect an advantage on another question.

**Hellish Rebuke exposed a false absence claim.** The procedure checking whether a reaction is available must ask whether the source of damage is visible. A log can preserve an accepted answer. If the procedure never asks, replay can reproduce the omission perfectly. Both full readers and selective Terra recovered that distinction. Selective Luna missed section 7 and inferred that the entire record lacked the example.

## What changed when the heading named the example?

The follow-up replaced "A missing question and a missing answer" with "Hellish Rebuke. Who asks about visibility and what does the log record?" The body stayed the same. Both new readers found the explanation and identified the procedure that needs the answer.

Terra proposed introducing a new damage source and checking the expected reaction with the source visible and hidden. Luna proposed the older multi-ray scenario, as full-text Luna had done. That test could exercise recovery without ever reaching the new source. Finding the passage and choosing a test that could expose the reported failure require separate checks.

The heading now gave readers both a search term and a clue to the answer. With one fresh response per model, the study cannot separate the effect of that cue from variation between runs. It did not test sustained human reading or whether a reader could resume the whole investigation.

## What to try next

Use the example name and the underlying question together. Where the answer spans sections, point to both the explanation and its qualification. Before declaring a gap, search the full text for the symptom, the example name, and synonyms. That fallback remains untested. A useful follow-up would record whether search recovers a missed passage and whether the reader then chooses a test that distinguishes the possible causes.
