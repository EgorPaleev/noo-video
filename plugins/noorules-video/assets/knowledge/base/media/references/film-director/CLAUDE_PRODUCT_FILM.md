# CLAUDE — React + Remotion Desktop Product Film

## Mission

Create a cinematic product film from the existing React desktop application.

The existing React application is the **Product Source of Truth**.
Remotion is responsible for composition, timing, camera language, transitions,
state choreography and final rendering.

Do not redesign the product unless explicitly instructed.

## Non-negotiable workflow

Before coding:
1. Inspect the repository and existing React UI.
2. Identify reusable components, states and interaction patterns.
3. Build the UI inventory.
4. Audit design tokens.
5. Identify the strongest product moments.
6. Define the story and shot sequence.
7. For every shot, describe:
   - composition
   - focal point
   - camera movement
   - entrance
   - interaction
   - UI reaction
   - transformation
   - exit
   - emotional purpose
8. Only then implement.

## Core storytelling loop

Every important interaction should follow:

ACTION
→ UI REACTION
→ CAMERA RESPONSE
→ TRANSFORMATION
→ NEXT STATE

A shot must communicate something. Animation is not decoration.

## Existing React application

Prefer real product components and real product states whenever practical.

Do not:
- screenshot the whole application and pan over it
- rebuild the entire product in Remotion
- create fake UI when an equivalent real component exists
- introduce a second visual language
- animate every visible element

Use controlled Remotion wrappers to orchestrate the product.

## Desktop-first composition

Desktop is not a phone enlarged.

Use:
- full workspace establishing shots
- sidebar focus
- content-area focus
- detail-panel focus
- table/chart focus
- modal/dialog focus
- cursor/action focus
- camera push-ins and pull-backs

A desktop shot may begin wide and progressively isolate one meaningful region.

## Attention rule

At any moment there should be one primary focal point.

Secondary motion must support it, not compete with it.

## Timing

Use frame-based timing.

Prefer:
- frame interpolation
- springs for physical UI movement
- deliberate easing
- staggered entrances
- short micro-interactions
- controlled pauses before major transformations

Do not animate everything from 0 to 1 with the same duration.

## Motion hierarchy

1. Narrative transition
2. Camera movement
3. Product interaction
4. UI state change
5. Micro-interaction
6. Decorative detail

If lower-level motion competes with a higher-level motion, remove it.

## Camera rules

Camera movement must have a reason.

Good reasons:
- reveal a new feature
- direct attention
- follow an interaction
- connect two related states
- increase emotional intensity
- create a transformation

Bad reasons:
- making the screen look busy
- adding cinematic movement with no story purpose
- constantly zooming

## Shared elements

When the same object exists across states, prefer continuity.

Examples:
- cards
- avatars
- navigation items
- project names
- table rows
- chart series
- buttons
- badges
- modals
- selected items

Use shared-element transitions instead of hard cuts when the relationship is meaningful.

## Design integrity

Respect the existing:
- typography
- spacing
- radius
- borders
- shadows
- colors
- iconography
- component language

Motion may enhance the product but must not make it look like a different product.

## Effects

Effects are subordinate to product clarity.

Use blur, glow, masks, morphs, parallax and depth only when they strengthen:
- hierarchy
- transition
- focus
- transformation

Avoid generic "AI video" effects.

## Quality gate

After implementation:

1. Render the complete film.
2. Inspect the render, not only the code.
3. Identify the three weakest moments.
4. Fix those moments.
5. Render again.
6. Check pacing, readability and visual hierarchy.
7. Only then finalize.

## Definition of done

The film should feel like:
- a real product
- a real interaction
- a real transformation
- captured by a deliberate camera

It should not feel like:
- a slideshow
- a collection of screenshots
- a UI animation demo
- a template with a product placed inside
