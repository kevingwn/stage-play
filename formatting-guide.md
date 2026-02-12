# Stage Play Formatting Guide

Reference for Dramatists Guild standard format, adapted for Markdown output.

---

## Title Page

```
                    [TITLE OF PLAY]
                          by
                    [Author's Name]

              Adapted from [source] by [original author]


                    [Contact information]
```

- Centered on the page. No page number.
- If adaptation: include "Adapted from..." credit.

---

## Dramatis Personae (Cast of Characters)

```
                    DRAMATIS PERSONAE

ELEANOR VOSS .............. A retired botanist, 60s
DANIEL VOSS ............... Her estranged son, 30s
RUTH ...................... Eleanor's neighbor, 70s
THE STRANGER .............. A mysterious visitor, ageless
```

**Rules:**
- Character names: ALL CAPS, left-aligned
- Alignment dots (`.....`) connect name to description
- Description: age, role/relationship, one key trait
- Order: protagonists first, then supporting, then minor
- Note doubling suggestions in parentheses if applicable: `(doubled with RUTH)`

---

## Setting

```
                        SETTING

A crumbling Victorian greenhouse and the overgrown garden
surrounding it. Late autumn. The present day, with memory
sequences set in the 1980s.

The play can be staged with a single set representing the
greenhouse interior, with lighting changes to suggest the
garden exterior and memory sequences.
```

- Placed after dramatis personae, before Act One
- Include time period, primary location(s), production notes

---

## Act and Scene Headers

```
                        ACT ONE

                        Scene 1
```

**Rules:**
- Act designation: ALL CAPS, centered, on its own line
- Scene designation: Title case, centered, below the act line
- Each new act starts on a new page (in Markdown: use `---` page break)
- Double-space between act and scene lines
- Optional scene subtitle in quotes: `Scene 3: "The Confession"`

---

## Stage Directions

### Block Stage Directions (scene-setting, major action)

```
        (Lights up on a modest kitchen. A worn table center
        stage, two mismatched chairs. Rain sounds from outside.
        JAMES, 40s, sits reading a newspaper. The front door
        opens. HELEN enters, soaking wet, carrying grocery bags.)
```

**Rules:**
- Indented from both margins (in Markdown: 8-space indent)
- Enclosed in parentheses
- Present tense always
- Character names in ALL CAPS on first appearance and throughout
- Describe what the audience **sees and hears**, not what characters feel internally
- Keep concise and actable — trust the actors

### Parenthetical Directions (brief, inline with dialogue)

```
HELEN
        (setting the bags down heavily)
    I thought you said you'd be home by six.
```

**Rules:**
- On its own line between character name and dialogue
- In parentheses, lowercase, indented
- Brief: one action or tone indicator
- Do NOT over-direct — avoid "she says with a mixture of sadness and resolve"

---

## Character Names and Dialogue

```
JAMES
    You're late.

HELEN
        (setting the bags down heavily)
    I thought you said you'd be home by six.

JAMES
    In this weather?

HELEN
    No, James, in imaginary weather.
        (Beat.)
    Could you at least help me with the bags?
```

**Rules:**
- Character name: ALL CAPS, on its own line
- Dialogue: indented 4 spaces beneath the character name
- Double-space (blank line) between one character's speech and the next
- If dialogue is interrupted by a stage direction, the character name is NOT repeated unless the interruption is a major block direction involving other characters
- `(Beat.)` or `(Pause.)` on its own line, indented, in parentheses

---

## Transitions and Technical Cues

```
                        (BLACKOUT)

                    END OF SCENE 1
```

```
        (Lights fade. Sound of rain intensifies. When
        lights rise again, it is morning.)
```

**Common transitions:**
- `(BLACKOUT)` — full darkness, major time/place jump
- `(Lights fade.)` — gentle transition
- `(Lights cross-fade to...)` — one area dims as another brightens
- `(Curtain.)` — end of act (traditional)
- `END OF SCENE [N]` — centered, after transition direction
- `END OF ACT [N]` — centered, followed by page break
- `END OF PLAY` — centered, final line of script

**Sound/lighting notation in stage directions:**
- Written as part of stage directions: `(Sound of a door slamming offstage.)`
- Technical cues: `(SOUND: thunder)` or `(LIGHTING: warm amber spot, center)`

---

## Complete Formatted Example

```
                    THE GROCERY RUN
                          by
                    Jane Playwright

              Adapted from a short story by J.P. Author


                    DRAMATIS PERSONAE

JAMES ..................... A tired husband, 40s
HELEN ..................... His sharp-tongued wife, late 30s


                        SETTING

A modest living room. A worn sofa faces the audience.
A small kitchen is suggested stage left by a counter
and a grocery bag. Late evening.


                        ACT ONE

                        Scene 1

        (Lights up on the living room. Rain sounds from
        outside. JAMES sits reading a newspaper. The front
        door opens. HELEN enters, soaking wet, carrying
        grocery bags.)

JAMES
    You're late.

HELEN
        (setting the bags down heavily)
    The bus broke down on Fifth Street. I walked
    the last eight blocks.

JAMES
    In this weather?

HELEN
    No, James, in imaginary weather.
        (Beat.)
    Could you at least help me with the bags?

        (JAMES folds the newspaper slowly, rises, and
        crosses to the bags. He picks one up, looks inside.)

JAMES
    You forgot the milk.

HELEN
    Of course I did.

        (HELEN exits to the kitchen. JAMES stands alone,
        holding the bag. The rain intensifies.)

                        (BLACKOUT)

                    END OF SCENE 1
```

---

## Markdown-Specific Adaptations

When outputting scripts as `.md` files:

| Standard Format | Markdown Rendering |
|---|---|
| Centered headers | Use heading syntax: `#`, `##`, or center with HTML `<center>` |
| Italicized stage directions | Wrap in `*italics*` or use indented parenthetical blocks |
| Page breaks between acts | Use `---` horizontal rule |
| Character names ALL CAPS | Write in ALL CAPS (Markdown preserves this) |
| Indentation | Use code blocks (`` ``` ``) for the full script to preserve spacing, OR use consistent manual spacing with non-breaking spaces |

**Recommended approach:** Output the script inside a single fenced code block (`` ``` ``) to preserve exact spacing and indentation. This is the most reliable method for Markdown rendering.

**Alternative:** For scripts that will be read directly (not rendered), write as plain text with consistent indentation — this is the approach used in the example above and throughout this guide.
