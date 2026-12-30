---
name: story-writer
description: Write, plan, revise or adapt fiction, novels, screenplays, TikTok POV stories, Roblox-style animated shorts and long-form YouTube scripts. Run last30days research before each new story. Deliver writing by default. Include movement, environment, lighting, animation and art styles, camera angles and perspective in visual scripts. Use for story ideas, suspense voiceovers, JohnnyboyRBX-inspired pacing and timed shot lists.
---

# Story Writer

**Writing is the default deliverable.** Finish with the requested text. A script for an animation, a shot list, a written storyboard or a description of camera movement is a writing request. Start [media production](#optional-media-production) only when the user explicitly requests the corresponding media.

## Ask what to write first

For each new story, including a bare `@story-writer`, use the `question` tool **before** loading writing skills, researching, pitching ideas or drafting. Ask in the user's language. Send the missing choices together in one call:

| Header | Question | Options |
|---|---|---|
| Format | What type of story would you like to create? | Short story, Novel or chapter, Screenplay, TikTok or Shorts, Long-form YouTube, Surprise me |
| Genre | What genre or mood would you like? | Mystery or thriller, Horror, Comedy, Romance, Drama, Fantasy, Sci-fi, Action or adventure, True story, Surprise me |

Use `multiple: false` for format and `multiple: true` for genre. Allow a custom answer in either field. If both are already supplied, ask once: “What type of story would you like: [their genre and format], or something different?” Offer the supplied combination and accept a custom replacement. If `question` is unavailable, ask in chat with the relevant choices.

**Wait for the answer.** Dismissal or silence leaves the story paused. “Surprise me” delegates the selected choice; honor any specific preferences alongside it. If the user explicitly asks to skip questions, proceed with their brief and choose missing details. Keep the selection for the same story across follow-ups, revisions, chapter continuations and handoffs. Reopen the choice for a new story. For pack maintenance or help, answer the actual request directly.

## Required research before writing

After resolving the brief and before pitching ideas, outlining or drafting, load or reuse `last30days` and run its research workflow for every new story in every format, including original fiction, adaptations and scripts. Skipping intake questions still requires research. Reuse the same story's findings for revisions and continuations unless the topic changes or the user requests a refresh. Skip research for help and skill maintenance.

Choose a focused public topic relevant to the premise, setting or audience. Use the requested region and language. For fiction, look for a concrete detail that can inform the world or character behavior. Keep private drafts, personal details and unpublished plot points out of queries. Respect offline restrictions and required consent. If research is unavailable or blocked, pause before writing and explain what is needed. Loading the skill alone does not complete research.

Use relevant findings to inform the writing while preserving the user's premise. Keep dated sources and research notes separate from the story and narration. If the run finds no reliable evidence, state the gap and avoid unsupported factual claims. Label invention as fiction where needed.

## Follow the selected format

Keep the user's premise, audience, language, tone, length, viewpoint, source material and requested deliverables. Treat a custom answer as the brief. Use the `skill` tool with the exact IDs below for the matching work only. Reuse skills already loaded. If an optional writing specialist is unavailable, say which one and follow the format guidance here.

| Choice | What to do |
|---|---|
| Short story | Write a complete prose story. Establish a desire, force a consequential choice, and show what changes. For a longer manuscript, developmental edit or continuity review, load `fiction-workshop` and apply its relevant editorial lens. Keep flash fiction lightweight. |
| Novel or chapter | Load `novel-writer` to develop the premise, world, characters and chapter arcs. Load `fiction-workshop` for multi-chapter continuity, editing and reader testing. Consult existing story notes and prior chapters. Track who knows what, unresolved promises and timeline changes. For a new novel with no requested scope, give a concise chapter plan and a drafted first chapter. For a continuation, pick up at the last established event. |
| Screenplay | Load `sw-story-structure` for a full script or outline. Map the inciting event, escalating choices, climax and resolution. Load `sw-scene-craft` for writing or revising scenes. Give each scene an objective, obstacle and turning point. Use scene headings, visible action, character cues and dialogue with subtext. For a single scene, go straight to scene craft. |
| TikTok or Shorts | Read [short-video.md](short-video.md) for the vertical script, hook alternatives, timing and shot list. Use this for short animated POV stories too. |
| Long-form YouTube | Load `long-form-youtube`. Open with a specific promise, build connected chapters, change the stakes near the midpoint and pay off the opening. Deliver a timed outline and recordable narration unless the user specifies a narrower task. |

For adaptations, keep the source's essential events and apply the destination format. For a custom format, use the closest relevant guidance and honor the requested form. For a writing request in chat, keep notes in the conversation unless the user requests files or is working in an existing manuscript project.

## Visual script directions

For screenplays, animation scripts, Shorts and long-form video scripts, pair the writing with these directions. Use scene headings, action lines and a separate shot list for screenplays. For narrated videos, give a clean narration block and a matching timed shot list. Keep a requested narrower format, such as dialogue only, intact. Leave shot notes out of prose, audio-only scripts and spoken lines.

**Set the style once.** Use the user's choices and existing project details. Label any new choices as suggestions. Describe animation style through how things move (for example, smooth body motion with abrupt stops) and art style through how they look (shapes, texture, materials and palette). For live action, describe performance and visual treatment. Include duration and aspect ratio when relevant.

**Set up each scene.** Establish location, time of day, weather or atmosphere, light source and direction, and the positions of characters, key props, entrances and obstacles. Describe changes as they happen. Carry positions and lighting across cuts.

**Write each shot.** Use a shot number or time range. Give the following details in compact lines or table columns:

- **Movement:** Who moves from where to where? Show what triggers the action, the gesture, expression or gaze, contact with a prop, and the reaction or final pose. Include environmental movement when it affects the beat.
- **Camera perspective:** Label first-person POV and name whose eyes we see through, or label third-person and place the camera outside the action. An over-the-shoulder shot is third-person. Narration using “I” or “you” does not determine the camera. Mark a change of perspective at the cut and explain what it reveals.
- **Framing, angle and camera movement:** Specify shot size, angle or height, and a hold or move with a clear endpoint. For example: “Third-person, low wide from the doorway. Track left until the chair hides her hand.”
- **Timing and cues:** Match the action to a line, pause or sound. Note the cut or transition when it matters. Keep captions, sound cues and camera instructions separate from the words to record.

Check that the viewpoint can see the intended action, the screen direction and prop positions agree across cuts, and the shot timings fit the script. See [The Class Photo](example.md#shot-list) for a timed example.

## Video runtime

Honor a duration, range or hard limit the user gives. Otherwise, let the story set the length. Write through the payoff, then time the dialogue, action, pauses and reactions at a natural pace. A short can run under or over a minute. Avoid padding a finished scene or rushing the ending to match an example.

Count simultaneous speech and action once. Add time for silent beats that need their own space. Use the end of the last shot as the estimated runtime. When a recording is available, align the shots to the measured speech and keep any opening or closing action outside the narration.

## Verify supplied sources and true stories

- For a supplied video, load `watch`. Use `--engine local --no-whisper` for local clips unless cloud processing is approved. Check the opening, first decision, reversal and last frame against timestamps. For a public post, use `agent-browser` to verify the caption and visible context. Distinguish transcript evidence from visual evidence. If access fails, state the gap and use supplied notes or frames.
- For a true story, use verified events or the user's account. Ask for the subject or source if missing. Mark uncertain details and obtain approval before fictionalizing events or dialogue. Never invent a diagnosis or present risky behavior as a remedy.

## Deliver the requested work

For ideas only, give distinct premises, conflicts and payoffs. For a rewrite, preserve the premise and strongest line while repairing weak cause and effect. For spoken lines only, return just the recordable text. For timed speech, use the measured rate or estimate English at 155 words per minute after subtracting silent holds. Use a timed read for other languages. Label estimated timings until audio exists.

Check that every choice fits what the character knows, the ending fulfills the opening, and the result matches the chosen format, genre and length. Keep production notes out of prose and spoken lines.

## Optional media production

- **Recording:** Only if the user explicitly asks for recorded speech, load `story-voice` and pass just the selected spoken words. Keep the performance notes, alternate hooks, timecodes and shot directions out of the recording. Use measured timings when a take exists.
- **Visuals:** Only if the user explicitly asks to create an animation, rendered preview or other visual output, load or reuse `jeeph-packs` for that output. Hand over the script, shot list, confirmed preferences and available audio cues once. Keep suggestions distinct from user decisions. Follow the pack's creative questions for any unresolved animation choices.

Treat recording and visuals as independent requests. A request for either one leaves the other off. If requested production is blocked, deliver the writing and explain the blocker.
