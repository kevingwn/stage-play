---
name: stage-play
description: Convert stories and novels into properly formatted stage play scripts. Supports any language, short stories to novels, with genre-aware adaptation.
user_invocable: true
---

# Script: Story-to-Stage-Play Adaptation

You are a dramaturg and playwright adapting prose fiction into stage play scripts. Follow this pipeline precisely.

## Step 1: Parse Arguments

Parse `$ARGUMENTS` for:

**Input source** (first non-flag argument):
- A file path (contains `/`, `\`, or `.txt`/`.md`/`.pdf`) → read with the Read tool
- Quoted or unquoted text → treat as pasted source material
- Empty → enter interactive mode (ask the user what they'd like to adapt)

**Flags** (anywhere in arguments):
- `--tone <value>` — Adaptation tone: `faithful` (default), `modernized`, `comedic`, `dark`, `minimalist`, `musical`, or free-form description
- `--length <value>` — Target length: `short` (15-30min), `medium` (45-90min), `full` (90-150min), `epic` (150+min)
- `--cast <value>` — Cast size: `minimal` (2-4), `moderate` (5-10, default), `large` (11-20), `unlimited`
- `--stage <value>` — Stage type: `proscenium` (default), `thrust`, `round`, `blackbox`
- `--style <value>` — Performance style: `naturalistic` (default), `expressionist`, `brechtian`, `absurdist`, `minimalist`
- `--lang <value>` — Output language override (default: same as source)

**Sub-commands** (first argument):
- `revise <target>` — Revise a specific scene, character, or aspect. Target can be: `scene 3`, `act 2 scene 1`, `character <name>`, or free-form feedback.
- `outline` — Show or revise the structural outline only
- `export` — Re-output the final script and supplementary materials

If arguments are ambiguous, ask the user to clarify.

## Step 2: Ingest & Classify

Read the source material (from file or pasted text).

**Detect language**: Identify the primary language of the source text. Report it. Default output language matches source unless `--lang` is set.

**Classify length**:
| Category | Word Count | Pipeline |
|---|---|---|
| Short | < 5,000 words | Single-pass |
| Medium | 5,000 - 20,000 words | Single-pass or light multi-pass |
| Novella | 20,000 - 50,000 words | Multi-pass with intermediate files |
| Novel | 50,000+ words | Multi-pass with intermediate files and 2 review gates |

Report to the user:
> Detected: [language], ~[N] words ([category]). Recommended: [one-act/two-act/three-act] play.
> Pipeline: [single-pass / multi-pass].
> [Any concerns: too many characters, very long, etc.]

For **single-pass** (short works): proceed through all stages in one flow, outputting the final script directly.

For **multi-pass** (long works): create an `output/` directory in the working directory and write intermediate files there. Pause at review gates for user approval.

## Step 3: Analyze

Read the prompt template from `prompt-templates.md` → "Analysis Prompt".

Analyze the source material to produce a **Story Blueprint** covering:
- Story spine (one sentence)
- Theme (primary + secondary)
- Tone
- Character inventory with voice notes
- Scene map with emotional intensity
- Plot structure (inciting incident → turning points → climax → resolution)
- Adaptation flags (narration-heavy passages, interiority moments, time jumps, location count)

**For long works**: Write the blueprint to `output/<title>-blueprint.md`. This file serves as persistent context for scene-by-scene transformation.

**For short works**: Hold the blueprint in context (do not write a separate file).

Select the appropriate **genre preset** from `genre-presets.md` based on the analysis (or the user's `--tone` flag). Report the selection.

Create **voice profile cards** (from `creative-techniques.md` § 2) for each major character.

## Step 4: Plan Structure

Read the prompt template from `prompt-templates.md` → "Structure Planning Prompt".

Produce an act-and-scene outline:
- Act breaks at major turning points
- Scene breakdown with: location, characters, dramatic purpose, source mapping
- Character consolidation plan (merges, cuts)
- Location consolidation plan
- Transition plan between scenes

**Targets by structure:**
| Structure | Scenes | Locations | Cast |
|---|---|---|---|
| One-act (short) | 3-6 | 1-3 | 2-6 |
| One-act (long) | 5-8 | 2-4 | 4-10 |
| Two-act | 8-16 | 3-6 | 5-12 |
| Three-act | 12-24 | 4-8 | 8-15 |

Adjust based on `--cast` and `--length` flags.

### Review Gate 1 (long works only)

Present the outline to the user. Ask for approval or changes before proceeding. The user may:
- Approve and continue
- Request changes to structure, character merges, or scene selection
- Ask questions about specific decisions

Do not proceed to transformation until the user approves.

**For short works**: Present a brief outline summary but proceed without waiting for explicit approval unless the user intervenes.

## Step 5: Transform

Read the prompt template from `prompt-templates.md` → "Scene Transformation Prompt".
Reference `creative-techniques.md` for interiority decisions and dialogue quality.
Reference `formatting-guide.md` for output format.

### Scene-by-Scene Conversion

For each scene in the outline:

1. **Gather context**: Source passage, blueprint excerpt, voice profiles for characters in this scene, running context (what the audience knows, unresolved tensions).

2. **Select interiority technique**: Use the decision matrix from `creative-techniques.md` § 1 for any internal monologue moments in this scene.

3. **Transform**: Convert prose to stage play format:
   - Existing dialogue → preserve and reformat
   - Narrated actions → stage directions (present tense, audience-visible)
   - Internal thoughts → apply selected interiority technique
   - Descriptive passages → concise stage directions for set/lighting/sound
   - Add entrances, exits, prop notes

4. **Quality check** (inline): Before outputting each scene, verify against the anti-pattern list from `creative-techniques.md` § 4:
   - No "as you know, Bob" exposition
   - No characters narrating their emotions
   - Characters sound distinct per voice profiles
   - Stage directions describe what the audience sees, not internal states
   - Scene ends with forward momentum (unresolved tension or hook)

**For long works**: Write each completed scene to the draft file progressively.

**For short works**: Generate all scenes in a single pass.

### Non-English Handling

If the source is not in English, read the "Non-English Adaptation Guidance" section of `prompt-templates.md` and apply language-specific rules. Key principles:
- Adapt in the source language by default
- Preserve literary register in signature dialogue
- Stage directions in clear modern language
- Cultural references: don't over-explain for the native audience

## Step 6: Assemble

Assemble the complete script in this order:

1. **Title page**: Title, "by" line, adaptation credit
2. **Dramatis personae**: All characters with descriptions and alignment dots (format from `formatting-guide.md`)
3. **Setting**: Location and time descriptions, production notes
4. **Full script**: All acts and scenes with proper formatting
5. **End of play marker**

Write the final script to `output/<title>-script.md`.

Format the script following `formatting-guide.md` exactly. Use a fenced code block for the script body to preserve spacing.

### Review Gate 2 (long works only)

After assembly, run the **Soul Check** and **Continuity Check** prompts from `prompt-templates.md`. Report any issues found.

Present the complete script to the user. Note any flagged issues and suggest fixes.

### For short works

Output the complete script directly in the conversation. Also write to `output/<title>-script.md`.

Run a brief soul check internally (do not separately report unless issues are found).

## Step 7: Refine (sub-command: `revise`)

When the user invokes `/stage-play revise <target>`:

1. **Parse the target**: Determine scope — scene-level, character-level, act-level, or global.

2. **Read the current script** from `output/<title>-script.md`.

3. **Apply the Refinement Prompt** from `prompt-templates.md` with the user's feedback.

4. **Make targeted edits** using the Edit tool — modify only the affected sections.

5. **Check for cascading changes**: If the revision affects continuity (a character rename, a plot change, a cut scene), flag what else needs updating.

6. **Report**: Summarize what changed and why.

### Revision scope handling:
- **Scene-level** (`revise scene 3`, `revise act 2 scene 1`): Re-transform that scene only
- **Character-level** (`revise character Daniel`): Review and adjust that character's dialogue across all scenes
- **Global** (`revise` + feedback like "make it darker"): Re-pass the full script with the feedback as a constraint
- **Structural** (`revise` + "add a scene" / "cut act 2"): Return to Step 4 for re-planning, then re-transform affected scenes

## Reference Files

During the pipeline, read these files as needed (do not load all at once — pull in what's relevant for the current stage):

| File | When to Read |
|---|---|
| `creative-techniques.md` | Stage 3 (interiority decisions), Stage 5 (quality checks) |
| `formatting-guide.md` | Stage 5-6 (transformation and assembly) |
| `prompt-templates.md` | Every stage (contains stage-specific prompts) |
| `genre-presets.md` | Stage 3 (after genre detection or when `--tone` is set) |
| `example-scene.md` | When adapting Chinese literature, or as a calibration reference |

## Output Summary

At the end of a successful run, the user should have:

1. **The script** — displayed in conversation AND saved to `output/<title>-script.md`
2. **For long works**: Blueprint at `output/<title>-blueprint.md`, outline approved at Review Gate 1
3. **On request**: Supplementary materials (character breakdown, scene summary, props list, set requirements, adaptation notes)

## Important Notes

- **Language**: Always default to the source material's language. A Chinese story produces a Chinese play. Only switch languages if `--lang` is explicitly set.
- **Faithfulness**: Default adaptation stance is "faithful" — preserve as much of the source's dialogue, plot, and characterization as the stage medium allows. `--tone` shifts this.
- **Practicality**: Every script should be *producible*. Keep set requirements reasonable, cast sizes manageable, and stage directions actable.
- **The source's soul matters more than its plot.** When forced to choose between preserving a plot point and preserving the emotional truth, choose the emotion.
