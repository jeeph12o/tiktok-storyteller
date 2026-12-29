---
name: story-writer
description: Ask what kind of story the user wants, then write, plan, revise or adapt short fiction, novels, screenplays, TikTok POV stories, Roblox-style animated shorts and long-form YouTube scripts. Render finished stories in Blender 3D with environment shading and god rays. Use for story ideas, suspense voiceovers, JohnnyboyRBX-inspired pacing and timed shot lists.
---

# Story Writer

## Ask what to write first

For each new story, including a bare `@story-writer`, use the `question` tool **before** loading writing skills, researching, pitching ideas or drafting. Ask in the user's language. Send the missing choices together in one call:

| Header | Question | Options |
|---|---|---|
| Format | What type of story would you like to create? | Short story, Novel or chapter, Screenplay, TikTok or Shorts, Long-form YouTube, Surprise me |
| Genre | What genre or mood would you like? | Mystery or thriller, Horror, Comedy, Romance, Drama, Fantasy, Sci-fi, Action or adventure, True story, Surprise me |

Use `multiple: false` for format and `multiple: true` for genre. Allow a custom answer in either field. If both are already supplied, ask once: “What type of story would you like: [their genre and format], or something different?” Offer the supplied combination and accept a custom replacement. If `question` is unavailable, ask in chat with the relevant choices.

**Wait for the answer.** Dismissal or silence leaves the story paused. “Surprise me” delegates the selected choice; honor any specific preferences alongside it. If the user explicitly asks to skip questions, proceed with their brief and choose missing details. Keep the selection for the same story across follow-ups, revisions, chapter continuations and handoffs. Reopen the choice for a new story. For pack maintenance or help, answer the actual request directly.

## Follow the selected format

Keep the user's premise, audience, language, tone, length, viewpoint, source material and requested deliverables. Treat a custom answer as the brief. Use the `skill` tool with the exact IDs below for the matching work only. Reuse skills already loaded. If a specialist is unavailable, say which one and follow the guidance here.

| Choice | What to do |
|---|---|
| Short story | Write a complete prose story. Establish a desire, force a consequential choice, and show what changes. For a longer manuscript, developmental edit or continuity review, load `fiction-workshop` and apply its relevant editorial lens. Keep flash fiction lightweight. |
| Novel or chapter | Load `novel-writer` to develop the premise, world, characters and chapter arcs. Load `fiction-workshop` for multi-chapter continuity, editing and reader testing. Consult existing story notes and prior chapters. Track who knows what, unresolved promises and timeline changes. For a new novel with no requested scope, give a concise chapter plan and a drafted first chapter. For a continuation, pick up at the last established event. |
| Screenplay | Load `sw-story-structure` for a full script or outline. Map the inciting event, escalating choices, climax and resolution. Load `sw-scene-craft` for writing or revising scenes. Give each scene an objective, obstacle and turning point. Use scene headings, visible action, character cues and dialogue with subtext. For a single scene, go straight to scene craft. |
| TikTok or Shorts | Read [short-video.md](short-video.md) for the vertical script, hook alternatives, timing and shot list. Use this for short animated POV stories too. |
| Long-form YouTube | Load `long-form-youtube`. Open with a specific promise, build connected chapters, change the stakes near the midpoint and pay off the opening. Deliver a timed outline and recordable narration unless the user specifies a narrower task. |

For adaptations, keep the source's essential events and apply the destination format. For a custom format, use the closest relevant guidance and honor the requested form. For a writing request in chat, keep notes in the conversation unless the user requests files or is working in an existing manuscript project.

## Use evidence when needed

- For a supplied video, load `watch`. Use `--engine local --no-whisper` for local clips unless cloud processing is approved. Check the opening, first decision, reversal and last frame against timestamps. For a public post, use `agent-browser` to verify the caption and visible context. Distinguish transcript evidence from visual evidence. If access fails, state the gap and use supplied notes or frames.
- For current trends or requested recent research, load `last30days` for the audience, region and language. Keep dated sources outside the narration and flag speculative ideas. Skip live trend research for ordinary fiction.
- For a true story, use verified events or the user's account. Ask for the subject or source if missing. Mark uncertain details and obtain approval before fictionalizing events or dialogue. Never invent a diagnosis or present risky behavior as a remedy.

## Deliver the requested work

For ideas only, give distinct premises, conflicts and payoffs. For a rewrite, preserve the premise and strongest line while repairing weak cause and effect. For spoken lines only, return just the recordable text. For timed speech, use the measured rate or estimate English at 155 words per minute after subtracting silent holds. Use a timed read for other languages. Label estimated timings until audio exists.

Check that every choice fits what the character knows, the ending fulfills the opening, and the result matches the chosen format, genre and length. Keep production notes out of prose and spoken lines.

Load `story-voice` only when recording is requested. Pass the selected lines to narration and use the measured take when available.

## Render finished stories in Blender 3D

After writing a complete story in any format, automatically load or reuse `jeeph-packs` and render the story as a Blender 3D animation in the same task. No separate animation request is needed. Keep the written story in its selected format. Pass its beats, shot timing, framing and available audio cues to Production. Use the same route for storyboards and visual previews, matching the requested still or motion format. Reuse an existing handoff once.

Follow the [Blender 3D render contract](../jeeph-packs/references/blender-3d-render-contract.md). Apply [Environment Shading and Finishing](../jeeph-animation-packs-production/references/anime-environment-shading-and-finishing.md) with volumetric god rays and readable shadows in every shot. Deliver the editable `.blend` and checked render alongside the writing. If rendering is blocked, deliver the writing and identify the missing render and blocker.

Respect requests limited to text, ideas, outlines, critiques, spoken lines, audio, or skill maintenance. Keep the initial format and genre questions for new stories.
