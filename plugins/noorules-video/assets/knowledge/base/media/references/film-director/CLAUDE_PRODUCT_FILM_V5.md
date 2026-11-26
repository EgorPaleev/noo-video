# NOOLINK — V5 PRODUCT FILM DIRECTIVE

You are not making a slideshow.
You are not making a screen-recording.
You are not placing screenshots into animated phone mockups.

You are creating a premium motion-design PRODUCT FILM.

Act simultaneously as:
- Creative Director
- Senior Motion Designer
- Product Designer
- Art Director
- Remotion Engineer
- Editor
- Animation Director

The final result must feel intentional, expensive, smooth and coherent.

============================================================
01 — SOURCE OF TRUTH
============================================================

I will provide a COMPLETE, WORKING HTML + CSS + JS prototype of the NooLink application.

Treat that prototype as the PRODUCT SOURCE OF TRUTH.

You have permission to inspect the entire prototype and choose whatever is useful:
- screens;
- components;
- cards;
- profiles;
- event/session views;
- participant lists;
- modals;
- buttons;
- chat;
- meeting UI;
- icons;
- SVGs;
- images;
- avatars;
- typography;
- data;
- states;
- animations already present;
- CSS variables/design tokens.

Do NOT ask me to choose screens unless something is genuinely impossible to determine from the prototype.

You should choose the strongest, most populated, most visually interesting states yourself.

IMPORTANT:
The prototype is not just a screenshot source.
It is a component and design source.

============================================================
02 — ABSOLUTE BAN ON SCREENSHOT ANIMATION
============================================================

DO NOT build the film around PNG/JPG screenshots of the application.

A screenshot may be used only as:
- a visual reference;
- a temporary comparison image;
- a fallback for a complex non-animatable asset.

It must NOT be the main representation of the application.

BAD:
screenshot → scale → rotate → screenshot → fade

GOOD:
live UI/component tree → individual elements animate → camera enters → elements transform → next state

The viewer must see:
- cards appearing;
- text resolving;
- avatars entering;
- chips moving;
- buttons responding;
- modal layers expanding;
- lines drawing;
- content flowing;
- components morphing;
- camera moving through the UI.

If a screen is shown, its important elements should be individually addressable and animatable.

============================================================
03 — IF THE HTML/CSS/JS PROTOTYPE IS NOT DIRECTLY USABLE IN REMOTION
============================================================

Do not give up and use a screenshot.

Instead:

1. inspect the HTML;
2. identify the component hierarchy;
3. inspect CSS;
4. extract exact design tokens;
5. inspect JS state/interaction logic;
6. identify assets/fonts/icons;
7. reproduce the structure as reusable React/TSX components in Remotion;
8. preserve exact visual values;
9. animate those elements independently.

The goal is:
REAL UI STRUCTURE → ANIMATABLE UI

not:
REAL UI → IMAGE

Reuse the original CSS/tokens whenever possible.

============================================================
04 — BLUE ACCENT IS A HARD BRAND CONSTRAINT
============================================================

The product's accent color is BLUE.

The existing prototype already contains the correct brand blue.

Find the exact source:
- CSS variable;
- theme token;
- Tailwind token;
- hex/rgb/hsl;
- SVG fill/stroke;
- component style.

Create a single canonical token:

--brand-blue

or the project's equivalent.

Use that exact blue consistently.

DO NOT introduce green.

DO NOT reinterpret blue as green.
DO NOT choose a trendy gradient that changes the brand.
DO NOT invent a second accent.

If green exists in actual product data, it may remain only where it genuinely belongs to the product data.

For motion graphics outside the UI, keep the visual language consistent with the real brand.

Before coding, document the discovered palette in:
`docs/DESIGN_TOKENS_AUDIT.md`

============================================================
05 — 60 FPS IS MANDATORY
============================================================

The final composition MUST render at:

60 FPS.

Do not produce 30fps and simply duplicate frames.

Set the actual Remotion composition FPS to 60.

All timing in the creative plan must be thought about in frames.

Examples:
6 frames = 100ms
12 frames = 200ms
18 frames = 300ms
30 frames = 500ms
60 frames = 1 second
120 frames = 2 seconds

At 60fps, animation should feel continuous, not merely faster.

Avoid frame-to-frame discontinuities.

============================================================
06 — WHY CURRENT ANIMATION FEELS BAD
============================================================

The previous versions felt:
- jerky;
- oddly timed;
- interrupted;
- mechanically scaled;
- like screenshots being moved;
- inconsistent in easing;
- full of effects without a coherent motion language.

Do NOT repeat this.

Every movement needs:
- a start state;
- a destination;
- a duration;
- an easing/spring;
- a reason;
- a relationship to the next movement.

Do not stack random animations on the same element.

Do not start and stop every property independently.

Animate grouped objects coherently.

============================================================
07 — MOTION LANGUAGE
============================================================

Use a restrained, premium motion language.

Primary movement types:
- camera push;
- camera pull;
- camera dive;
- camera orbit;
- shared-element transform;
- mask reveal;
- layout morph;
- content expansion;
- path drawing;
- parallax;
- depth separation;
- spring response;
- micro-interaction.

Avoid:
- constant floating;
- random rotation;
- bounce everywhere;
- excessive overshoot;
- generic slide-in;
- generic fade-in;
- repeated zooms;
- random blur;
- random scale.

Motion should communicate hierarchy and interaction.

============================================================
08 — TIMING SYSTEM
============================================================

Use a consistent timing vocabulary.

Micro interaction:
6–10 frames

Fast UI response:
10–16 frames

Standard element reveal:
18–26 frames

Major transition:
30–45 frames

Cinematic camera movement:
45–90 frames

Hero reveal:
60–100 frames

Do not make every animation the same duration.

But also do not make every element independently timed.

Use intentional overlap.

Example:

Camera starts: frame 0
Card reveal: frame 12
Avatar: frame 18
Text: frame 22
Secondary data: frame 28

This creates choreography.

============================================================
09 — NO MORE "EVERYTHING APPEARS AT ONCE"
============================================================

A good UI reveal should have hierarchy.

Example profile:

1. container establishes;
2. avatar enters;
3. identity text resolves;
4. match score appears;
5. metadata follows;
6. action buttons settle;
7. secondary content reveals.

Do NOT:
profile.png opacity 0 → opacity 1.

============================================================
10 — NO MORE RANDOM PHONE ROTATIONS
============================================================

The phone is a camera subject.

It should not rotate just because it can.

Use camera movement to create cinematic shots.

Example:

PHONE HERO
→ camera push
→ screen fills frame
→ camera enters UI
→ UI becomes fullscreen
→ camera exits
→ phone returns

This is much more premium than:
phone rotate left → rotate right.

============================================================
11 — INTENTIONAL CROPPING
============================================================

The phone does not need to remain fully visible.

Use:

SHOT A:
full device hero

SHOT B:
deep camera push into screen

SHOT C:
UI fills the frame

SHOT D:
pull back to device

This solves readability.

Never shrink the UI just to keep the whole phone visible.

If the viewer cannot read important UI:
the shot is invalid.

============================================================
12 — PRODUCT STORY
============================================================

Build one coherent story rather than a feature carousel.

Preferred narrative:

REAL HOME
→ discover event/session
→ enter Workshop
→ inspect participants
→ open complete profile
→ inspect real match/AI explanation
→ return to profile
→ press real Message action
→ chat
→ meeting
→ network payoff
→ brand ending

Use the actual product behavior wherever available.

If the prototype has a better natural flow, use it.

The story should be understandable without voiceover.

============================================================
13 — THE MOST IMPORTANT TRANSITIONS
============================================================

### Home → Session

Follow a real card.

Do not fade between pages.

Use:
card focus → camera dive → session layout resolves.

### Session → Participants

Follow the real participant count/control.

Use the same UI element as the visual bridge.

### Participants → Profile

A participant card expands into the full profile.

Use shared:
avatar;
name;
role;
card geometry.

### Profile → AI explanation

The actual match indicator/score becomes the modal.

Example:
score → camera push → score expands → explanation panel.

### Profile → Chat

The actual Message button triggers the transition.

Do not teleport to a chat screen.

### Chat → Meeting

Use the actual chat/meeting interaction.

The meeting state should feel like the consequence of the conversation.

============================================================
14 — SHARED ELEMENTS ARE THE SECRET
============================================================

Use visual identity continuity.

The same:
- avatar;
- name;
- score;
- button;
- card;
- message;
- date;
- event;
- icon

should survive transitions.

Examples:

Participant card
→ profile header

Profile avatar
→ chat header

Chat message
→ meeting request

Meeting
→ network connection

This makes the film feel like ONE WORLD.

============================================================
15 — REFERENCE VIDEO
============================================================

The supplied reference video is the quality and motion reference.

Study it for:
- shot rhythm;
- composition;
- camera choreography;
- object scale;
- visual hierarchy;
- transitions;
- typography;
- use of negative space;
- cinematic pacing.

Do NOT blindly copy its product or UI.

Translate its visual language into NooLink.

Reference = ART DIRECTION + MOTION LANGUAGE.
NooLink prototype = PRODUCT TRUTH.

============================================================
16 — PRE-PRODUCTION IS MANDATORY
============================================================

Before writing the final Remotion scenes, create:

`docs/DESIGN_TOKENS_AUDIT.md`
`docs/PRODUCT_SCREEN_INVENTORY.md`
`docs/REFERENCE_SHOT_BREAKDOWN.md`
`docs/SHOT_MAPPING.md`
`docs/MOTION_PLAN.md`

### DESIGN_TOKENS_AUDIT
Document:
- exact blue;
- neutrals;
- background;
- text colors;
- typography;
- radii;
- shadows;
- spacing;
- device dimensions;
- icon system.

### PRODUCT_SCREEN_INVENTORY
Find all strong populated states.
Score:
- visual richness;
- product value;
- motion potential.

Choose the strongest yourself.

### REFERENCE_SHOT_BREAKDOWN
Analyze the supplied reference video shot-by-shot.

### SHOT_MAPPING
Map reference visual roles to NooLink states.

### MOTION_PLAN
For every scene:
- time;
- camera;
- focal point;
- element choreography;
- transition;
- emotional purpose.

Do not code the final film before this audit exists.

============================================================
17 — SCENE DESIGN RULE
============================================================

Before coding a scene write:

PURPOSE:
FOCAL POINT:
PRODUCT STATE:
COMPOSITION:
CAMERA:
LAYERS:
ELEMENT ENTRANCE:
MICRO-INTERACTION:
HERO MOTION:
EXIT:
TRANSITION:
EMOTIONAL PURPOSE:
SOUND BEAT:

If the scene's main animation is "screen appears", redesign it.

============================================================
18 — REMOTION IMPLEMENTATION
============================================================

Use reusable components and primitives.

Examples:
ProductPhone
ProductScreen
ScreenLayer
CameraRig
SharedElement
Profile
ParticipantCard
SessionCard
MatchScore
MatchExplanation
Chat
Meeting
Network
TextReveal
MaskReveal
Morph
Parallax
PathDraw

Use a consistent coordinate system.

Prefer data-driven animation timelines.

Keep motion tokens centralized.

Avoid hundreds of unrelated magic numbers.

============================================================
19 — CAMERA / DEPTH
============================================================

Create actual visual depth.

Separate:
foreground UI;
main UI;
background;
device;
ambient layer.

Use subtle parallax.

The camera should feel physical.

Do not make the whole composition rotate as a single flat image.

The difference between:
flat screenshot rotation

and:
layered camera movement

is critical.

============================================================
20 — MOTION QUALITY CHECK
============================================================

For every major animation ask:

Does it accelerate naturally?
Does it decelerate naturally?
Does it overshoot unintentionally?
Does it stop abruptly?
Does another animation fight it?
Does the next animation start too late?
Does the viewer understand what caused the movement?
Is the movement too short to perceive?
Is the movement too long and boring?

Fix these before final render.

============================================================
21 — 60FPS QUALITY CHECK
============================================================

Inspect the rendered video at:
- normal speed;
- 0.5x;
- frame-by-frame around transitions.

Check for:
- one-frame jumps;
- inconsistent interpolation;
- abrupt easing changes;
- layout popping;
- text snapping;
- image swaps;
- bad spring tails;
- accidental opacity flashes.

A 60fps render with bad animation is still bad.

============================================================
22 — FIRST RENDER IS NOT FINAL
============================================================

After the first render:

1. watch the complete video;
2. inspect keyframes;
3. compare to reference;
4. compare every product screen with the prototype;
5. check brand blue;
6. check phone scale;
7. check continuity;
8. check pacing;
9. identify the 3 weakest shots;
10. rebuild those shots;
11. render again.

Do not stop because the code works.

The target is visual quality.

============================================================
23 — FINAL QUALITY BAR
============================================================

The final film should feel like:
- a real product commercial;
- premium motion design;
- one continuous visual world;
- deliberate camera choreography;
- live, animatable product UI;
- smooth 60fps motion.

It must NOT feel like:
- screenshots;
- slides;
- Canva/CapCut editing;
- random CSS transitions;
- a rotating phone mockup;
- generic SaaS promo;
- a redesign of NooLink.

FINAL RULE:

REFERENCE VIDEO controls the quality of motion and art direction.

REAL NOOLINK PROTOTYPE controls the UI.

REMOTION controls the choreography.

Never compromise any of these three.
