# Prompt Templates

Stage-specific prompts for the adaptation pipeline. Claude reads and follows the relevant template at each stage.

---

## Analysis Prompt (Stage 2)

Use at the beginning of adaptation to understand the source material.

```
Analyze the source material and produce a Story Blueprint:

1. STORY SPINE: Complete this sentence:
   "[PROTAGONIST] must [OBJECTIVE] but [OBSTACLE] forces [CHOICE] leading to [CONSEQUENCE]."

2. PRIMARY THEME: One sentence capturing the central idea.

3. SECONDARY THEMES: 2-3 supporting ideas.

4. TONE: 2-3 adjectives describing the dominant emotional register.

5. CHARACTERS: For each named character:
   - Name and aliases
   - Role (protagonist / antagonist / supporting / minor)
   - 3-5 key traits with textual evidence
   - Relationships to other characters
   - Arc summary (how they change)
   - Voice notes (speech patterns, vocabulary, verbal tics)
   - Approximate presence (% of text they appear in)

6. SCENE MAP: For each distinct narrative segment:
   - Location and time
   - Characters present
   - Key events
   - Emotional intensity (1-10)
   - Dialogue vs narration ratio

7. PLOT STRUCTURE:
   - Inciting incident
   - 3-5 major turning points
   - Climax
   - Resolution
   - Any subplots

8. ADAPTATION FLAGS:
   - Heavy narration segments (need transformation)
   - Internal monologue moments (need interiority technique)
   - Time jumps (need transition handling)
   - Total location count and consolidation suggestions
   - Signature dialogue to preserve verbatim
```

---

## Structure Planning Prompt (Stage 3a)

Use after analysis to plan the act/scene breakdown.

```
Based on the Story Blueprint, create an act-and-scene structure:

CONSTRAINTS:
- Source length category: [short/medium/novella/novel]
- Target act structure: [one-act / two-act / three-act]
- Maximum distinct locations: [N]
- Maximum cast size: [N]
- User preferences: [tone, style, stage type flags if any]

For each scene in the outline, specify:
1. Act and scene number
2. Title (brief, evocative)
3. Which source segments it covers
4. Stage location
5. Characters on stage (entrances and exits)
6. One-line dramatic purpose: "In this scene, [what changes]"
7. Key moments or dialogue to preserve
8. Estimated length (short / medium / long)

Also specify:
- Which characters are merged and how
- Which subplots are cut and why
- Where act breaks fall and the dramatic question at each curtain
- Transition plan between scenes (blackout, cross-fade, continuous)
```

---

## Scene Transformation Prompt (Stage 3b)

Use per-scene during the transformation pass.

```
Transform the following source passage into stage play format.

SCENE CONTEXT:
- Position: Act [X], Scene [Y]: "[Title]"
- Location: [setting description]
- Time: [time of day, season]
- Characters on stage at opening: [list]
- Entrances during scene: [character, when]
- Exits during scene: [character, when]
- Scene purpose: [from structure plan]
- Emotional arc: [starting emotion] → [ending emotion]

RUNNING CONTEXT:
- Story spine: [one sentence]
- What the audience knows so far: [bullet list]
- Unresolved tensions carrying into this scene: [bullet list]

CHARACTER VOICES (abbreviated profiles for characters in this scene):
[paste relevant voice profile cards]

TRANSFORMATION RULES:
1. Preserve existing dialogue from the source — adapt format only
2. Convert narrated actions to stage directions (present tense, what the audience SEES)
3. Convert internal thoughts using: [specified interiority technique for this scene]
4. Add entrance/exit directions for all characters
5. Note essential props
6. Maintain the source's emotional tone and pacing

ANTI-PATTERN GUARDS:
- No "as you know, Bob" exposition
- No characters narrating their own emotions ("I feel angry!")
- No novelistic stage directions ("She felt sadness wash over her")
- Characters must sound distinct per their voice profiles
- Do not resolve the scene's tension neatly — leave hooks

SOURCE TEXT:
[paste relevant source passage]

Output the scene in stage play format following the formatting guide.
```

---

## Continuity Check Prompt (Stage 3c)

Use after all scenes are drafted.

```
Review the complete draft script for continuity errors:

1. ENTRANCES/EXITS: For each scene, verify:
   - Every character who speaks has entered the scene
   - Characters who exited a previous scene are accounted for
   - No character is simultaneously in two locations

2. PROPS: Track every prop mentioned:
   - Where is it introduced?
   - Is it used when needed?
   - Does it disappear without explanation?

3. TIMELINE: Verify:
   - Events happen in logical order
   - Time references are consistent ("yesterday" matches actual scene gap)
   - Characters reference past events accurately

4. INFORMATION: Check:
   - Characters don't know things they haven't been told on stage
   - Setup/payoff pairs are complete (nothing set up without payoff, nothing paid off without setup)

5. CHARACTER: Verify:
   - Names are consistent (no switching between aliases without reason)
   - Character behavior is consistent with their arc progression
   - No character drops out of the play without resolution

Flag any issues found with scene references and suggested fixes.
```

---

## Soul Check Prompt (Stage 4/5)

Use after assembly to validate tone and theme preservation.

```
Compare the adapted script against the source material's soul:

1. THEME CHECK: Does each scene serve the primary theme?
   List scenes that drift from the theme and explain how.

2. TONE CHECK: Read the dialogue aloud mentally. Does it feel like
   it belongs in the same world as the source? Flag tonal
   inconsistencies.

3. EMOTIONAL ARC: Map the emotional intensity across scenes.
   Does the arc build properly? Is the climax the emotional peak?

4. VOICE CHECK: Do characters sound like themselves from the
   source? Flag any character whose dialogue feels generic.

5. SPIRIT TEST: Would a fan of the original recognize the work's
   spirit? What feels faithful? What feels lost?

6. AUDIENCE TEST: Can someone who has NEVER read the source
   follow the play? Is essential information planted clearly?

For each issue found, suggest a specific revision.
```

---

## Refinement Prompt (Stage 5)

Use when processing user revision requests.

```
Revise the script based on user feedback.

FEEDBACK: [user's feedback text]
SCOPE: [global / act-level / scene-level / character-level / line-level]
AFFECTED SECTIONS: [act.scene numbers or character names]

CURRENT TEXT (affected section):
[paste current script text]

ORIGINAL SOURCE (for reference):
[paste relevant source passage]

CHARACTER VOICE PROFILES (if character-level revision):
[paste profiles]

REVISION RULES:
1. Address the feedback directly
2. Maintain consistency with unchanged sections
3. Preserve the story spine and primary theme
4. Keep character voices consistent
5. Do not introduce new continuity errors
6. If the revision requires cascading changes to other scenes, flag them

Output the revised section, then summarize what changed and why.
```

---

## Non-English Adaptation Guidance

### General Principles
- **Default**: Adapt in the source language. A Chinese story becomes a Chinese-language play.
- **Override**: If `--lang` flag is set, adapt in the target language.
- Stage directions may use either the source language or English depending on expected production context.

### Chinese Literary Adaptation (中文文学改编)

When adapting Chinese fiction (classical or modern):

- **Classical/semi-classical language** (文言文 or 半文半白): Preserve the literary register in signature dialogue. For new dialogue, match the source's register — if the source mixes classical and vernacular (as Lu Xun does), the adaptation should too.
- **Honorifics and forms of address**: Preserve period-appropriate address forms (先生, 老爺, etc.). These carry social information.
- **Four-character idioms (成语)**: Keep in character dialogue where the source uses them — they define voice. Kong Yiji's "君子固窮" and "多乎哉？不多也" are character-defining.
- **Stage directions**: Write in modern vernacular Chinese for clarity, regardless of the source's literary register.
- **Character names**: Use the name form most common in the source (full name, surname only, title, nickname). Note: Chinese stage plays typically use the same character name format as the source.
- **Cultural context**: Do NOT add explanatory dialogue for cultural references that the target audience (Chinese-speaking) would understand. If adapting for a non-Chinese audience with `--lang en`, add brief contextual hints through dialogue or stage directions.
- **Rhythm**: Chinese drama has strong rhythmic traditions. Pay attention to line length and cadence, especially in emotional peaks.
