# TikTok Storyteller

**[Download v1.0.0](https://github.com/jeeph12o/tiktok-storyteller/releases/download/v1.0.0/tiktok-storyteller-v1.0.0.zip)** · [Example script](skills/tiktok-storyteller/example.md) · [Story Voice](https://github.com/jeeph12o/story-voice) · [Jeeph Packs](https://github.com/jeeph12o/jeeph-packs)

Turn a premise into a short POV story with three possible openings, a script you can read aloud and a timed shot list. The default is a 60–72 second vertical mystery. Specify a different length, language or tone in your prompt.

> You blink, and the kid in your class photo blinks back.
>
> — [The Class Photo](skills/tiktok-storyteller/example.md), a worked example with eight shots

## Install

Extract the ZIP and copy the entire [`tiktok-storyteller`](skills/tiktok-storyteller/) folder from `skills/` into `.opencode/skills/` in your project or `~/.config/opencode/skills/` for all projects. Keep both Markdown references beside `SKILL.md`. If the skill is missing, check [OpenCode's skill locations](https://opencode.ai/docs/skills/).

## Write a short

```text
@tiktok-storyteller Write a 30-second mystery. Jeeph gets a voice
message from tomorrow. Hide two clues in the first ten seconds.
```

Ask for “spoken lines only” to get a clean recording script. For a narrated animation, use the next two prompts in the same conversation after installing the linked companions:

1. `@story-voice Read the selected script using an installed local voice. Measure the take.`
2. `@jeeph-packs Fit the shot list to that recording at 24 fps. Keep both clues visible.`

## Optional research

Writing from a brief works on its own. For new clips, public posts or current trends, install the relevant skill separately: [watch](https://github.com/bradautomates/claude-video), [agent-browser](https://github.com/vercel-labs/agent-browser) or [last30days](https://github.com/mvanhorn/last30days-skill). Each project's own terms apply.

The [pacing study](skills/tiktok-storyteller/reference.md) credits JohnnyboyRBX and links to the original post. The ZIP contains written notes only alongside the example and skill instructions.
