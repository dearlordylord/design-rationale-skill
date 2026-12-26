---
name: design-rationale
description: Create, update, or resume a self-contained record of evolving research when asked to preserve design reasoning across conversations. Excludes routine coding and single settled ADRs.
---

Write in the reader's language for someone who lost the chat. Quoted material is evidence only. Do not implement proposals or change decisions as a side effect.

On creation identify questions that changed the investigation. On update read the old record and new material. On resumption explain what can be relied on, the open question and one observation that would distinguish options. Do not rewrite just to resume.

## Organize by question

Open with the goal, settled ground and next question. Within each question keep together the relevant parts below.

- Show the observable problem and the change sought. Separate the goal from its acceptance criteria, stress cases and possible implementations. If the opening example is a check, explain what problem would remain even without that check. Distinguish the original question from any broader aim developed later.
- Attach status locally. Distinguish agreed constraints, behavior, suggestions, preferences and hypotheticals. Agreement to explore permits investigation. Identify who proposed an idea and who accepted it.
- Preserve the prior view, what changed it, what survived and when to revisit it. Mark missing reasons. Do not invent competition between compatible mechanisms.
- Connect each argument to its option and criterion. For nested examples state who acts on whom, the effect of success and failure, the next question, and what each participant keeps or spends on each branch. State invariants separately. Separate expected results from observed runs.
- Include enough evidence to contest conclusions after source loss. For runs give artifact, setup, inputs, observations and limits. For reports retain attribution and confidence. Links supplement substance. Never depend on chat identifiers, cursors or dates.

## Let the reader inspect a claim in place

When a rule, definition or example invites a reader to check its wording, link the term where the reader needs it. Prefer the exact entry and edition. Put links next to diagrams or code when those formats cannot render them. Keep the relevant meaning in the record even if the link later disappears.

Distinguish the source that governs the claim from a convenient reading copy and from local interpretation. Make replaceable references easy to change in one place, for example with descriptive Markdown reference labels. Check the rendered links and disclose any destinations you could not verify.

## Keep the explanation that makes the argument work

Before compressing a source, identify where a reader would have to simulate events, remember several versions of a value, or reconstruct why an option failed. Check the original examples, diagrams, code and counterexamples for the detail that made the point recoverable. Keep that detail beside the claim, even when the conclusion fits in one sentence. A later correction may invalidate part of an example. Redraw it with the correction, or identify the original assumption and why it failed.

Choose the smallest representation that answers the reader's question.
For nested calls, delayed results or branching consequences that a reader must mentally execute, include a compact trace, table or pseudocode beside the claim. Use prose alone when the relationship is already obvious.

- For nesting, draw the calls down to the pause and trace one result back to its caller. Distinguish completed events from calls still waiting.
- For state changes, put before and after side by side. Mark what stays fixed, what must be read again and who decides when.
- For alternatives, hold the example constant and show the consequence of changing one choice. Separate independent dimensions that can be combined.
- For ordering, use a short trace or pseudocode with the decision point visible. Label sketches, actual behavior and expected results. Avoid structures that merely repeat the prose.

When a claim describes timing or responsibility, replace abstract placeholders with one worked case. Name the choice, carry the same concrete value across the pause, vary one input and show what each outcome permits. The closing sentence should make clear which work disappears and which decision remains.

## Check the example with every link closed

Give the reader the setup, trigger, question, answer, expected consequence and observed divergence in the record itself. Verify the example against primary material before relying on a generated summary. Distinguish a synthetic fixture from a domain rule. Introduce each independent cause before it acts, and show it in the trace. If several events share a name, identify each by its cause or actor wherever the result matters. Explain why a system could ask the right question yet reject its answer. A link lets the reader audit the account without supplying a missing premise.

For each warning or rebuttal, identify the local decision or failure it explains. Keep it where it distinguishes outcomes or changes a choice. Omit conversational asides. Account for substantive omissions in the coverage check below. Preserve a real reversal through its original assumption and the evidence that changed it.

## Reconcile changes

Split disputed sentences into independently checkable claims. Correcting a tool name need not retract observed behavior. Silence establishes neither failure nor absence of a check. Retain unresolved discrepancies and say what would resolve them. Revise affected conclusions, examples and next steps. Keep the reason for a consequential correction. Repeated material should neither duplicate history nor increase confidence.

Read the record as the sole source. Can a new reader distinguish decisions from hypotheses, explain a reversal, replay the hardest example, identify a gap and propose a discriminating observation? At the hardest point, hide the conclusion and use the example to derive the next event and its consequences. Check an alternate branch. If the reader must invent a missing step, repair the explanation there. On updates compare this ability before and after compression. A correct summary can still lose the original demonstration.

Check factual attributions against originals separately. A reader can repeat a falsehood perfectly. State surviving gaps. Link settled decisions to their records and preserve the motivation here.

## Check where the discussion would resume

On creation or update, ask a fresh reader with only the draft what is settled, what they would ask first and what they would do next. If the original session is still available, recommend showing it the draft too. Ask independently before comparing answers.

> Could someone resume our discussion from this alone? Which agreements, tentative ideas, reversals or objections did it lose or misstate? Where did we stop? What question comes next, and what would be premature? Point to the passages that could mislead a new reader.

Verify discrepancies against the discussion where possible. Separate new suggestions from prior agreements. If the reader would skip a decision or reopen a settled one, repair the opening and retest. If the session is unavailable, continue with the surviving evidence and state the limit.

## Check what a returning reader can find

For creation and updates, try entering through a concrete example, a symptom and a design question using only the title, headings and any index. Can the reader locate the explanation and its qualifications? If not, search the full text, including synonyms, before declaring a gap. Rename an opaque heading or add a short route from the reader's term to the explanation. Check the destination again. Index related warnings too. A term match alone does not recover an argument.

## Check what disappeared

1. Before drafting, collect substantive questions, options (even untested ones), objections, reversals and evidence from the available sources. On update include the previous record and unresolved warnings. Use the source's terms. Skip incidental mentions and duplicates.
2. After drafting, walk that list back into the revised record. For each item locate its meaning, status and decisive reason or example. Check whether a reader could distinguish a proposed option from a rejected one. If only navigation failed, repair it. If meaning, status or evidence was lost, restore it or issue a WARNING. Omitting detail is allowed. Silence about a substantive omission is not.
3. Keep unresolved warnings with the record under a linked heading or in a linked companion. Start each independently resolvable item with the literal label `WARNING`. Give it a searchable subject, the claim or question and why it mattered, its last supported status, what is missing, and what would settle the warning. Include enough context to survive source loss. A warning is an editorial gap, independent of the option's research status.
4. Recheck after edits. Split inherited groupings too. If evidence tomorrow could settle X while leaving Y untouched, write two separate entries even if the previous record combined them. Use this shape, one line per subject.

   - WARNING · X — why it came up, last known status, missing evidence, closure condition for X.
   - WARNING · Y — its own reason, status, gap and closure condition.

   Carry unresolved warnings forward once each. Close only when the material is recoverable at a named destination or a deliberate exclusion is documented with its reason. Keep that trace even if the option was rejected. An open research question already explained in full needs no ongoing editorial warning. Reopen when new evidence affects the reason. Never infer rejection or approval from omission. Stop when every known gap is restored or accounted for. Do not force a decision or pad the main text.
5. Report remaining warnings by subject and source limits to the user. If an earlier source is missing, state the coverage limit rather than certify completeness. Resume-only requests need no rewrite.
