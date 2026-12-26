# Design Rationale

Pick up a design discussion after the original conversation is gone. This agent skill keeps the questions people asked, the evidence that changed their minds, and the options still worth exploring.

A decision record tells you what the team chose and why. A design rationale can also tell you why a promising idea was tried first, what the trial actually showed, and what would make the team reconsider it. Keep accepted decisions in their existing records and link to them.

## Install

The portable instructions are in [skills/design-rationale/SKILL.md](skills/design-rationale/SKILL.md). Copy or link that directory into your agent's skill directory, using its installation instructions. No runtime, plugin, Codex API or executable dependency is required.

If your agent cannot load skills, give it the file directly.

```text
Read skills/design-rationale/SKILL.md and use its instructions to update
design/distances.md from the attached notes.
```

The optional `agents/openai.yaml` supplies Codex interface metadata. Other agents can ignore it. Invocation syntax and automatic loading depend on the host. Ask for this workflow explicitly when you want to create, update or resume a record.

### Codex installation

Ask Codex's `$skill-installer` to install `skills/design-rationale` from this repository. To use an editable checkout, run these commands from the repository root.

```sh
dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dir"
ln -s "$PWD/skills/design-rationale" "$dir/design-rationale"
```

Start a new Codex session. Codex automatic invocation is disabled by the supplied metadata. The skill does not watch sessions or recover material lost before an update.

## Use

Give the agent the record, if one exists, and the new material you want it to incorporate. The examples use Codex’s invocation syntax. On another host, invoke the skill by its supported name or ask the agent to read SKILL.md directly.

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

The trials used Codex sessions and the models named in the reports. Other agent hosts have not been exercised. The portable instructions can be used there, but their behavior still needs verification.

These small trials exposed failures. They do not establish a best format, a success rate or a guarantee of completeness. The skill supplies editorial instructions. It has no automatic way to verify the truth of a report.

[MIT license](LICENSE)
