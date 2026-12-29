# Story Writer

**[Download v2.0.0](https://github.com/jeeph12o/tiktok-storyteller/releases/download/v2.0.0/story-writer-v2.0.0.zip)** · [Example script](skills/story-writer/example.md) · [TikTok pacing study](skills/story-writer/reference.md) · [Story Voice](https://github.com/jeeph12o/story-voice) · [Jeeph Packs](https://github.com/jeeph12o/jeeph-packs)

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

For ideas only, ask for distinct premises, conflicts and payoffs. For a clean recording script, ask for "spoken lines only". [The Class Photo](skills/story-writer/example.md) shows three openings, a voiceover and eight timed shots.

## Automatic Blender 3D rendering

After writing a complete story in any format, Story Writer automatically renders it as a Blender 3D animation in the same task. It keeps the writing in its selected format and delivers the editable `.blend` and checked render alongside the story. Storyboards and visual previews use the same route.

Rendering uses the companion [Jeeph Packs](https://github.com/jeeph12o/jeeph-packs) skills installed beside `story-writer`:

- The [Blender 3D render contract](https://github.com/jeeph12o/jeeph-packs/blob/v1.7.0/skills/jeeph-packs/references/blender-3d-render-contract.md) covers the editable scene, lighting proof and final media.
- [Environment Shading and Finishing](https://github.com/jeeph12o/jeeph-packs/blob/v1.7.0/skills/jeeph-animation-packs-production/references/anime-environment-shading-and-finishing.md#volumetric-god-rays) covers volumetric god rays and readable shadows in every shot.

Install [Jeeph Packs v1.7.0 or newer](https://github.com/jeeph12o/jeeph-packs/releases/tag/v1.7.0) alongside Story Writer for automatic rendering. If rendering is blocked, Story Writer still delivers the writing and identifies the missing render and blocker. Requests limited to text, ideas, outlines, critiques, spoken lines, audio or skill maintenance skip rendering. The relative links inside `SKILL.md` point to these sibling skill folders; use the links above when reading on GitHub.

## Narration and timing

Narration is optional and separate. Install [Story Voice](https://github.com/jeeph12o/story-voice) to record or prepare audio. After Story Writer delivers the story, continue in the same conversation:

1. `@story-voice Read the selected script using an installed local voice. Measure the take.`
2. `@jeeph-packs Fit the shot list to that recording at 24 fps. Keep both clues visible.`

Story Writer passes the selected spoken lines to narration and the beats, shot timing, framing and available audio cues to Jeeph Packs Production. When a recording arrives later, give its measured take to Jeeph Packs so the shot timing can be refitted.

## Separate writing skills

Story Writer uses these separately installed skills for the relevant formats. Its built-in instructions also work on their own.

- [Novel Writer](https://skills.sh/yangsonhung/awesome-agent-skills/novel-writer) and [Fiction Workshop](https://skills.sh/rhavekost/author-toolkit/fiction-workshop) for chapter planning, continuity and editing.
- [Story Structure](https://skills.sh/jtydhr88/screenwriting-skills/sw-story-structure) and [Scene Craft](https://skills.sh/jtydhr88/screenwriting-skills/sw-scene-craft) for screenplays.
- [Long-Form YouTube](https://skills.sh/yaxeen/storytelling-skills/long-form-youtube) for narrated videos.

## Optional research

Writing from a brief works on its own. For supplied videos, public posts or current trends, install the relevant skill separately: [watch](https://github.com/bradautomates/claude-video), [agent-browser](https://github.com/vercel-labs/agent-browser) or [last30days](https://github.com/mvanhorn/last30days-skill). Each project's own terms apply.

The [pacing study](skills/story-writer/reference.md) credits JohnnyboyRBX and links to the original post. The ZIP contains Markdown instructions and examples only.
