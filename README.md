# Agent skills for engineering reviews

Four opt-in Codex skills for reviewing plans, implementations, architecture, and groups of pull requests. One developer or agent proposes and implements the work. A separate reviewer checks the claims. The project owner decides what to change and when to ship.

| Skill | Use it when you want to know | Default output |
| --- | --- | --- |
| [`$plan-review`](skills/plan-review/SKILL.md) | Will this plan deliver what we asked for? | Feedback in chat |
| [`$senior-reviewer`](skills/senior-reviewer/SKILL.md) | Does the implementation actually meet the requirements? | Chat and an append-only review record |
| [`$architecture-review`](skills/architecture-review/SKILL.md) | How does this system work, and which tradeoffs matter? | Discussion in chat |
| [`$pr-consolidation`](skills/pr-consolidation/SKILL.md) | Which changes are worth keeping, and how do they fit together? | Assessment in chat |

## Install

From a local checkout of this repository, run the following in a POSIX shell. The links point to the skills in this checkout. Existing installations are left alone.

```sh
mkdir -p "$HOME/.agents/skills"
for skill in plan-review senior-reviewer architecture-review pr-consolidation; do
  target="$HOME/.agents/skills/$skill"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf 'Already exists, skipping %s\n' "$target"
  else
    ln -s "$PWD/skills/$skill" "$target"
  fi
done
```

Open a fresh Codex session and select the skill by name. All four have implicit invocation disabled. Review changes to this checkout before updating it, since the links use the files here directly.

## Try a review

Paste a proposed plan or supply its path after the prompt.

```text
$plan-review low
Check the proposed change against the original request. Are we adding work
that could wait for evidence from users?
```

```text
$architecture-review high
Trace the path from a user request through the background worker.
What happens if the process stops between writing a file and marking the job complete?
```

```text
$senior-reviewer
Review the checkout for PR #42 against the agreed plan. The implementer
has left the fixes uncommitted. Verify the current working tree.
```

```text
$pr-consolidation
Review PRs #42, #43 and #47. Which changes depend on each other?
Which can ship separately? What would you leave out?
```

Plan, architecture, and consolidation reviews accept `low`, `med` or `medium` (the default), and `high`. More depth means more investigation. The threshold for recommending additional work stays the same.

## Working with a reviewer

The reviewer inspects code and existing evidence without running builds, tests, or application code. Share the original request, relevant operating assumptions, and the implementer's summary. Ask for the failure scenario behind a concern before deciding to act on it.

The formal review workflow uses a [wt](https://github.com/rzofchak-a2ai/wt) project container. A checkout and its review record might look like this.

```text
widget/
├── main/
├── retry-fix/
├── reviews/pr-42.md
└── coordination/
```

The reviewer writes first. The implementer appends responses to the same file, and the reviewer independently verifies the fixes. Owner decisions stay distinct from fixes. See the [example review cycle](examples/review-cycle.md) for a two-batch handoff.

The shared folders are outside Git. If a review target cannot be verified or written, the formal reviewer can report in chat. For a different workspace layout, adapt the document paths in the skills before using file output. The other three skills only write a document when explicitly requested.

These are instructions for the agent. Configure filesystem permissions separately if you need write restrictions enforced by the environment.
