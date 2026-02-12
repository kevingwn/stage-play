# Genre Presets

Genre-specific modifiers applied during transformation. Claude selects or the user specifies via `--tone`.

---

## Drama / Literary Fiction

**Priority:** Theme and character depth over plot completeness.

- Lean into silence, subtext, physical staging
- Cut plot complexity to focus on fewer, deeper scenes
- Allow scenes to breathe — longer scenes, fewer of them
- Soliloquy and physical directions work best for interiority
- Stillness is a valid dramatic tool

**Prompt modifier:**
> Prioritize emotional truth and thematic depth over plot completeness. Silence and stillness are valid dramatic tools. Write stage directions that trust the actors — suggest, don't dictate. Every scene should leave the audience with a feeling, not just information.

**Pacing:** Slow build, sustained tension, earned catharsis. Typical scene count: 4-8 for one-act, 8-14 for two-act.

---

## Comedy

**Priority:** Timing, rhythm, and escalation.

- Preserve comedic set-ups and payoffs as paired units (never separate them across scenes)
- Asides work great for ironic commentary
- Physical comedy beats should be described in stage directions
- Use the rule of three for running gags
- Quick transitions maintain comedic momentum

**Prompt modifier:**
> Preserve comic timing: set-up and payoff must appear in the same scene or in clear callback structure. Write stage directions for physical comedy beats. Each scene needs at least one laugh moment. Use the rule of three. Dialogue should be snappy — cut anything that slows the rhythm. Asides to the audience are encouraged for ironic commentary.

**Pacing:** Rapid-fire scenes, quick transitions, escalating chaos. Typical scene count: 6-10 for one-act, 10-18 for two-act.

---

## Thriller / Mystery

**Priority:** Suspense, information control, and reveals.

- Manage what the audience knows vs. what characters know (dramatic irony)
- End scenes on unresolved tension or cliffhangers
- Use lighting and sound cues to build unease
- Asides create dramatic irony; physical tension directions build dread
- Short, punchy scenes with rapid escalation

**Prompt modifier:**
> Control information flow carefully. The audience should learn key facts at precisely the right moment — not too early (kills suspense) and not too late (feels arbitrary). Build tension through what characters DON'T say. End every scene on unresolved tension. Include sound and lighting cues that create unease. False resolutions before the true climax are encouraged.

**Pacing:** Fast cutting between scenes, especially in Act 2. Build to false resolution, then true climax. Typical scene count: 6-10 for one-act, 12-20 for two-act.

---

## Romance

**Priority:** Chemistry, emotional vulnerability, and obstacles.

- The central relationship IS the spine — every scene must advance, complicate, or test it
- Physical proximity and distance as staging tools (longing glances, near-touches, the space between characters)
- Preserve all key romantic milestones (first meeting, first conflict, declaration, reunion)
- Confidant dialogue and physical directions for interiority

**Prompt modifier:**
> The central relationship is the spine. Every scene must advance, complicate, or test the romance. Write physical stage directions that convey attraction and tension through proximity, touch, and eye contact. Preserve all key romantic milestones from the source. Allow intimate scenes time to breathe — don't rush emotional vulnerability. The audience should feel the pull between the characters.

**Pacing:** Slow build to midpoint crisis, then accelerating toward resolution. Intimate scenes need room. Typical scene count: 5-8 for one-act, 10-16 for two-act.

---

## Fantasy / Sci-Fi

**Priority:** World-building translation, spectacle within budget, preserving wonder.

- Abstract staging over literal representation — a spotlight can be magic; five actors in unison can be a dragon
- Narrator works exceptionally well for world-building exposition
- Ensemble physical theater for creatures, magic, supernatural elements
- Sound and lighting over props for fantastical effects
- Establish the rules of the world early and clearly

**Prompt modifier:**
> Translate fantastical elements into theatrical conventions: physical theater, lighting, sound, ensemble movement. Do NOT write directions requiring special effects a standard theater cannot achieve. Convey wonder through theatrical imagination, not literal representation. A spotlight can be magic; coordinated movement can be a battle; a sound cue can be a dragon. Use a narrator to establish world rules efficiently. Action sequences become choreographed movement, described in stage directions as intent rather than exact choreography.

**Pacing:** Establish world rules in Act 1, then let the story take over. Action sequences need clear staging. Typical scene count: 6-10 for one-act, 12-18 for two-act.

---

## Historical Fiction

**Priority:** Period authenticity in dialogue, connecting past to present themes.

- Period-appropriate speech that remains accessible to modern audiences
- Avoid anachronisms but don't make dialogue so archaic it alienates
- Staging should SUGGEST the period through key props and costumes, not full historical recreation
- Frame narratives (present-day character looking back) help audiences connect
- Soliloquy and narrator both work well for interiority

**Prompt modifier:**
> Use period-appropriate dialogue that feels authentic but accessible to modern audiences. Avoid anachronisms in speech but don't make it so archaic that audiences disengage. Staging should suggest the period through a few key props, costume notes, and sound design rather than full historical recreation. If the source uses a frame narrative, consider preserving it — it helps modern audiences connect with historical material. Highlight the universal themes that make the historical setting relevant today.

**Pacing:** Can use frame narrative for pacing control. Period scenes should feel immersive. Typical scene count: 5-8 for one-act, 10-16 for two-act.

---

## Selecting a Genre

**Auto-detection**: If the user doesn't specify `--tone`, Claude analyzes the source material's genre and tone during the Analysis stage and selects the most appropriate preset. The selection is reported to the user for confirmation.

**Override**: `--tone comedic`, `--tone thriller`, etc. override auto-detection.

**Blending**: For source material that crosses genres (e.g., a comedy-thriller), Claude combines relevant modifiers from multiple presets. The user can also specify: `--tone "dark comedy"` or `--tone "romantic thriller"`.

**Custom**: If the user provides a free-form tone description, Claude uses it directly as the prompt modifier instead of a preset.
