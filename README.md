# Story Writer

**[Download v2.0.1](https://github.com/jeeph12o/tiktok-storyteller/releases/download/v2.0.1/story-writer-v2.0.1.zip)** · [Example script](skills/story-writer/example.md) · [TikTok pacing study](skills/story-writer/reference.md) · [Story Voice](https://github.com/jeeph12o/story-voice) · [Jeeph Packs](https://github.com/jeeph12o/jeeph-packs)

**Story Writer delivers writing by default.** Recording and animation are separate options.

Story Writer (formerly TikTok Storyteller) is an OpenCode skill for short stories, novels and chapters, screenplays, TikTok or Shorts scripts and long-form YouTube videos. Type `@story-writer` to choose a format and genre. You can mix genres, type your own answer, or choose **Surprise me**. The writer waits for your choice and remembers it while you work on the same story.

| Format | Try asking for |
| --- | --- |
| Short story | A comedy about two neighbors secretly returning the same borrowed ladder |
| Novel or chapter | A fantasy chapter told by the only person in town who remembers yesterday |
| Screenplay | A tense train station scene where neither sister wants to board first |
| TikTok or Shorts | A 30-second POV mystery with two hidden clues and a timed shot list |
| Long-form YouTube | A ten-minute narrated adventure with a midpoint reversal |

If you include both format and genre, the writer asks you to confirm them once. Add "skip questions" to go straight to drafting. To change direction later, describe the change in the same conversation.

## Install

Download the ZIP and copy the [`story-writer`](skills/story-writer/) folder from `skills/` into `.opencode/skills/` in your project or `~/.config/opencode/skills/` for all projects. Keep the three supporting Markdown files beside `SKILL.md`. See [OpenCode skill locations](https://opencode.ai/docs/skills/).

Coming from TikTok Storyteller? Remove the old `tiktok-storyteller` folder and use `@story-writer` instead. Existing TikTok and Shorts prompts still work through the **TikTok or Shorts** format.

## Write a story

```text
@story-writer Write a 30-second TikTok mystery. Jeeph gets a voice
message from tomorrow. Hide two clues in the first ten seconds.
```

For ideas only, ask for distinct premises, conflicts and payoffs. For a clean recording script, ask for "spoken lines only". [The Class Photo](skills/story-writer/example.md) shows alternative openings, narration and a timed shot list.

## Visual scripts and timing

A request for an animation script, written storyboard or shot list produces text. The script describes how the characters move, what the scene looks like and where the light comes from. Each shot specifies perspective, framing, camera movement and timing. Spoken lines stay separate so you can read them straight into a microphone.

Give a runtime or let the story set the pace. The writer counts overlapping speech and action once and allows time for silent reactions. Timings are estimates until a recording is available.

## Optional recording and animation

Ask for either step independently. You can also request both.

- **Record narration:** Install [Story Voice](https://github.com/jeeph12o/story-voice). Try `Record only the selected narration and measure the take.`
- **Create visuals:** Install [Jeeph Packs](https://github.com/jeeph12o/jeeph-packs). Try `Animate the opening shot using the approved style and lighting.` Story Writer passes along the script, shot list, confirmed preferences and available audio cues. The animation team can ask about any choices you left open.

## Separate writing skills

Story Writer uses these separately installed skills for the relevant formats. Its built-in instructions also work on their own.

- [Novel Writer](https://skills.sh/yangsonhung/awesome-agent-skills/novel-writer) and [Fiction Workshop](https://skills.sh/rhavekost/author-toolkit/fiction-workshop) for chapter planning, continuity and editing.
- [Story Structure](https://skills.sh/jtydhr88/screenwriting-skills/sw-story-structure) and [Scene Craft](https://skills.sh/jtydhr88/screenwriting-skills/sw-scene-craft) for screenplays.
- [Long-Form YouTube](https://skills.sh/yaxeen/storytelling-skills/long-form-youtube) for narrated videos.

## Optional research

Writing from a brief works on its own. For supplied videos, public posts or current trends, install the relevant skill separately: [watch](https://github.com/bradautomates/claude-video), [agent-browser](https://github.com/vercel-labs/agent-browser) or [last30days](https://github.com/mvanhorn/last30days-skill). Each project's own terms apply.

The [pacing study](skills/story-writer/reference.md) credits JohnnyboyRBX and links to the original post. The ZIP contains Markdown instructions and examples only.
