# DESKTOP REACT IMPLEMENTATION CONTRACT

## Architecture

The existing React application remains the product implementation.

Remotion should orchestrate it rather than duplicate it.

Preferred separation:

React:
- product components
- product state
- data presentation
- interaction visuals

Remotion:
- timeline
- camera
- scene sequencing
- controlled state changes
- transitions
- cinematic framing

## Reuse

Prefer importing:
- existing components
- existing tokens
- existing icons
- existing layout primitives
- existing visual states

If a component is too coupled to runtime application state, create a thin presentation adapter rather than rebuilding its visual language.

## Determinism

Remotion renders must be deterministic.

Avoid depending on:
- current time
- random values without seeded randomness
- network responses during render
- unstable browser state

Use explicit scene data and controlled mock/product state when necessary.

## Desktop density

Do not attempt to show every UI element at equal visual importance.

Use the camera and composition to control density.

The product may be visually complex.
The film should not be cognitively complex.
