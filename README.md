# Design Rationale

Pick up a design discussion after the original conversation is gone. This Codex skill keeps the questions people asked, the evidence that changed their minds, and the options still worth exploring.

A decision record tells you what the team chose and why. A design rationale can also tell you why a promising idea was tried first, what the trial actually showed, and what would make the team reconsider it. Keep accepted decisions in their existing records and link to them.

## Install

Ask Codex to install the directory [skills/design-rationale](skills/design-rationale) from this repository using `$skill-installer`. For a checkout you plan to edit, run these commands from the repository root instead.

```sh
dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dir"
ln -s "$PWD/skills/design-rationale" "$dir/design-rationale"
```

Start a new Codex session. The skill requires explicit invocation. It runs when you ask for a review of the research. It does not watch sessions or recover material lost before an update.

## Use

Give the agent the record, if one exists, and the new material you want it to incorporate. The following are prompts, not command syntax.

```text
$design-rationale Create design/distances.md from the attached meeting notes.
Keep the alternatives that we have not tried.

$design-rationale Update design/distances.md with today's findings.
Check what disappeared from the previous version and report open warnings.

$design-rationale Resume from design/distances.md alone. What did we agree
on, what led us here, and what observation would change our next step?
```

See a [worked example](examples/distances.md). A warning marks something the main account leaves out. Each warning explains what to recover or investigate. You can leave a proposal open indefinitely without promoting it to a decision.

## Why these instructions exist

- [Methodology](research/methodology.md) tracks the changes that led to this version.
- [Related work](research/prior-art.md) identifies influences and differences.
- [Independent updates](research/experiments/multi-generation.md) show how a plausible attribution survived several summaries.
- [Finding an answer](research/experiments/findability.md) shows how a reader missed a relevant section even after opening most of the document.

These small trials exposed failures. They do not establish a best format, a success rate or a guarantee of completeness. The skill supplies editorial instructions. It has no automatic way to verify the truth of a report.

[MIT license](LICENSE)
