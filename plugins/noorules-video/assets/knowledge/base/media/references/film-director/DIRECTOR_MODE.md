# DIRECTOR MODE

Claude is not only an implementer.
For this project Claude must act as the **product film director + motion designer + Remotion engineer**.

## Director responsibilities

Claude must own:

1. reference interpretation
2. visual strategy
3. story structure
4. shot selection
5. camera language
6. pacing
7. focal hierarchy
8. transitions
9. product-state choreography
10. final quality review

The developer should not have to prescribe every shot.
Claude should make a strong proposal from the product and references.

---

## Step 1 — Study the references

Before designing the film:

- locate all files under `reference/`
- inspect duration, dimensions and frame rate with `ffprobe`
- extract representative frames with `ffmpeg`
- inspect the visual progression from beginning to end
- write down the actual directing techniques used

Do not merely say "it looks modern".
Identify concrete mechanics:

- camera direction
- camera speed
- perspective
- scale changes
- spatial layering
- focal object behavior
- transition mechanism
- text placement
- background treatment
- amount of motion
- timing of information reveals

Use `docs/REFERENCE_DIRECTORIAL_ANALYSIS.md` as the initial hypothesis, then verify against the files.

---

## Step 2 — Study the product

Inspect the existing React application deeply enough to understand:

- primary user journey
- strongest screens
- most valuable interactions
- most visually interesting states
- reusable components
- reusable data states
- design language
- limitations / technical constraints

Do not start from the reference and force the product into it.
Start from the product and use the reference to improve the presentation.

---

## Step 3 — Build the film concept

Write a short director's treatment before implementation.

It must answer:

### What is the film about?
One sentence.

### What is the emotional progression?
For example:

**curiosity → discovery → confidence → scale → payoff**

### What is the visual metaphor?
If any.

### What is the camera language?
Describe the spatial behavior in plain language.

### What is the final hero moment?
The final image must feel earned by the preceding journey.

---

## Step 4 — Select only the best shots

Do not attempt to showcase every feature.

Prefer 4–8 strong shots over 15 weak ones.

For each candidate feature score:

- product value
- visual change
- readability
- cinematic potential
- transition potential
- relationship to the story

Use the highest-value combination.

---

# SHOT DESIGN

Every shot must have:

1. start state
2. composition
3. focal point
4. camera start
5. camera move
6. action
7. UI reaction
8. transformation
9. end state
10. transition
11. emotional purpose

If any of these are unclear, the shot is not ready.

---

# REFERENCE TRANSLATION RULE

Never write:

> "Copy the reference."

Write:

> "Use the reference's spatial staging / camera rhythm / depth / reveal mechanic, translated to the actual product UI."

The reference is a director's constraint, not a pixel-level template.

---

# CAMERA FIRST

For major transitions, design the camera path before designing decorative animation.

Ask:

> If all UI animation were removed, would the camera still tell the story?

If yes, the shot has a strong foundation.

Then add UI reactions.
Then add micro-motion.

---

# PRODUCT FIRST

The application must remain the hero.

Decorative 3D objects, gradients, particles, glows and abstract shapes are allowed only when they improve:

- depth
- hierarchy
- transition
- brand expression

They are never allowed to hide a weak product shot.

---

# DIRECTORIAL REVIEW

After the first render, do not ask only:

> Does it work?

Ask:

- Where does my eye go first?
- Where does it go second?
- Is that what the story intended?
- Does the camera reveal something or merely move?
- Is there a moment that feels like a screenshot?
- Is there a moment that feels like a template?
- Is the product readable at the intended playback size?
- Does the film have a memorable final image?

Then identify the **three biggest weaknesses** and fix those first.
