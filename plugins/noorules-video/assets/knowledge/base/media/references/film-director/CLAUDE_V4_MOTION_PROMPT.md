# NOOLINK — V4 MOTION / LIFE PASS
## Claude Code Prompt

The current promo is visually clean, but it still feels like a sequence of screens inside a phone.

THIS IS NOT ACCEPTABLE.

I do NOT want more decorative effects.
I want the product itself to feel alive.

Your task is to perform a serious MOTION + STORY + INTERACTION pass over the existing Remotion promo.

Do not throw away the real NooLink design.
Do not redesign the product.
Do not replace the UI with invented UI.
Do not use green as an accent.
Do not turn the film into a screenshot slideshow.

============================================================
1. PRODUCT SOURCE OF TRUTH
============================================================

I have a complete working HTML + CSS + JS prototype.

Inspect the ENTIRE prototype before making decisions:
- HTML
- CSS
- JS
- assets
- SVGs
- icons
- fonts
- data
- states
- modals
- interactions
- existing animations

The prototype is the source of truth for the actual NooLink UI.

You should choose the strongest and most populated states yourself.

IMPORTANT:
Do not simply capture a screen and animate it as a bitmap.

If a prototype screen is needed in Remotion:
- reproduce its component structure;
- reuse exact visual values;
- create individual animatable layers;
- animate the actual elements.

A screenshot can only be used as a temporary visual reference or fallback for an asset that genuinely cannot be reconstructed.

============================================================
2. THE CORE PROBLEM
============================================================

The current film behaves like:

SCREEN
→ ZOOM
→ SCREEN
→ ZOOM
→ SCREEN
→ FADE

Replace that architecture with:

ACTION
→ UI REACTION
→ CAMERA FOLLOWS
→ ELEMENT TRANSFORMS
→ NEW STATE

The viewer should feel that they are actually navigating the application.

Every major transition must have a visual cause.

Bad:
Profile disappears → Chat appears.

Good:
Profile → camera moves to "Написать" → button reacts → chat grows from that interaction.

============================================================
3. MAKE THE PRODUCT FEEL ALIVE
============================================================

Static screens are forbidden as the primary storytelling mechanism.

Inside each important screen, animate individual elements.

Example:

PROFILE

container settles
→ avatar enters
→ name resolves
→ role appears
→ match score draws
→ skills/tags appear
→ action buttons settle

Do not make the whole profile appear with one opacity animation.

Use hierarchy and stagger.

But keep it restrained.
Premium motion is NOT "everything moves".

============================================================
4. HOME SCREEN
============================================================

The Home screen should feel like the application is opening.

Suggested choreography:

0–8 frames:
device settles naturally.

8–18:
screen establishes.

12–28:
header/greeting resolves.

20–42:
main event/session card appears.

32–55:
secondary actions/cards appear.

45–70:
camera identifies the most important event.

The exact timing may change after inspection.

The important thing:
the UI must visibly assemble.

============================================================
5. PROGRAM / SESSION
============================================================

The Program screen is one of the strongest product states.

Do not simply show it.

Make the timeline live.

For example:

Program title resolves
→ timeline draws
→ session cards enter with subtle stagger
→ selected session becomes visually dominant
→ camera follows it

Then:

THE SELECTED SESSION CARD MUST BECOME THE SESSION SCREEN.

Do NOT:

Program screenshot
→ fade
→ Workshop screenshot.

Instead:

SESSION CARD
→ expands
→ surrounding content moves away
→ card geometry morphs
→ session UI fills the frame.

The transition must communicate:
"I opened this exact session."

============================================================
6. PARTICIPANTS
============================================================

Participants should not appear as a static list.

Reveal individual participant cards with controlled stagger.

Example:

6–10 frames between entries.

Use:
opacity
+ translate
+ tiny scale
or another subtle combination.

Then select ONE participant.

The participant card must become the profile.

Shared elements:
- avatar
- name
- role
- identity

must remain visually continuous.

Do not teleport from list → profile.

Use:

PARTICIPANT CARD
→ focus
→ expand
→ PROFILE

============================================================
7. FULL PROFILE — IMPORTANT
============================================================

The profile must be fully readable.

Do not immediately zoom into the match score.

Give the viewer enough time to understand:
- person
- role/company
- about
- skills
- actions
- match information

Then make the match score the hero.

The profile should feel like a real product state, not a graphic mockup.

============================================================
8. 91% MATCH — WOW MOMENT
============================================================

This is one of the major visual peaks.

The match score must be alive.

Suggested sequence:

PROFILE
→ camera push
→ match score becomes focal point
→ circular progress draws
→ number counts to 91%
→ subtle highlight
→ score becomes the source of the explanation

Do NOT simply:
opacity 0 → opacity 1.

Use actual geometry.

Then transform the score into the AI explanation.

Concept:

91%
↓
circle expands
↓
AI explanation grows from the score
↓
modal/content resolves

The explanation must feel CAUSED by the score.

============================================================
9. AI EXPLANATION
============================================================

Do not make the AI explanation look like a completely unrelated page.

It should be visually connected to the profile.

Preserve:
- person identity
- avatar
- match score
- relevant UI context

Use depth:
profile behind
→ score in front
→ explanation layer expands.

Avoid giant black transitions.

Avoid:
screen → black → modal.

============================================================
10. PROFILE → CHAT
============================================================

The chat must originate from the profile.

Use the REAL "Написать" / message action from the prototype.

Sequence:

camera returns toward profile action
→ button press / interaction
→ button responds
→ transition begins from that element
→ chat header resolves
→ messages appear

Do not use:
profile → fade → chat.

============================================================
11. CHAT MUST FEEL REAL
============================================================

Do not show an already-completed chat screen.

Show a tiny amount of life.

For example:
message appears
→ typing indicator
→ reply
→ second message

Only 2–3 meaningful messages are necessary.

Use real product styling and data from the prototype.

The chat should lead naturally into the meeting.

============================================================
12. CHAT → MEETING
============================================================

The meeting must be CAUSED by the conversation.

Example:

message
→ "Давайте встретимся?"
→ action
→ date/time UI expands
→ meeting confirmation

The meeting screen should not appear as an unrelated page.

Use shared elements from the chat where possible.

============================================================
13. MAP / LOCATION
============================================================

If the product contains a map/location state, make it spatially alive.

Do not simply display the map.

Use:
- route drawing;
- moving location marker;
- destination pulse;
- subtle camera movement.

The route should be drawn, not instantly displayed.

Use the real blue brand accent.

============================================================
14. FINAL NETWORK
============================================================

The final network should be a PAYOFF for everything we saw.

Do not generate an arbitrary network graphic.

Build it conceptually from:
- people;
- sessions;
- conversations;
- meetings.

The visual logic:

PERSON
→ CONNECTION
→ CHAT
→ MEETING
→ NETWORK

Then pull the camera back.

The network becomes the final brand composition.

Finish with the NooSoft / NooLink brand treatment already present in the project.

Use a short 3-word slogan separated by dots.

Example structure only:
CONNECT. MEET. GROW.

Choose wording appropriate to the actual product if a better existing brand phrase exists.

============================================================
15. CAMERA
============================================================

The camera is the main storytelling tool.

Do NOT rotate the phone just because it looks cool.

Every camera movement needs a target.

Good:

phone hero
→ camera push
→ screen fills frame
→ camera enters UI
→ close-up
→ interaction
→ pull back.

Good:

participant card
→ camera follows selected card
→ card expands
→ profile.

Bad:

phone rotates
→ phone rotates
→ phone rotates.

Avoid decorative camera movement with no narrative purpose.

============================================================
16. INTENTIONAL CROPPING
============================================================

The phone does NOT need to stay fully visible.

If important UI is too small:
PUSH IN.

A professional sequence can be:

FULL PHONE
→ HALF PHONE
→ SCREEN
→ UI CLOSE-UP
→ FULLSCREEN UI
→ PULL BACK.

The viewer must be able to understand important product details.

Do not sacrifice readability just to show the entire phone.

============================================================
17. SHARED-ELEMENT TRANSITIONS
============================================================

This is a mandatory technique.

Use the same visual object to connect states.

Examples:

participant avatar
→ profile avatar

profile match score
→ AI explanation

profile message button
→ chat

chat message
→ meeting

meeting/person
→ network

The viewer should subconsciously understand:
"This is the same thing continuing."

============================================================
18. MOTION LANGUAGE
============================================================

Use a restrained premium motion system.

Preferred:
- smooth camera easing;
- controlled spring;
- mask reveals;
- layout morphs;
- shared-element transforms;
- path drawing;
- staggered UI;
- subtle parallax;
- micro-interactions.

Avoid:
- random floating;
- excessive bounce;
- constant rotation;
- generic fades;
- random blur;
- repeated scale animations;
- overshooting springs everywhere;
- abrupt stopping.

Motion must have hierarchy.

============================================================
19. TIMING
============================================================

Render at TRUE 60 FPS.

Think in frames.

6f ≈ 100ms
12f ≈ 200ms
18f ≈ 300ms
30f ≈ 500ms
60f = 1s
90f = 1.5s

Suggested vocabulary:

micro interaction:
6–10f

fast UI response:
10–16f

element reveal:
18–26f

major transition:
30–45f

cinematic camera:
45–90f

hero:
60–100f

Use overlap.

Do not make every animation start after the previous one finishes.

============================================================
20. WHY THE CURRENT ANIMATION FEELS JERKY
============================================================

Before implementing, inspect existing animations for:

- too many independent properties;
- conflicting easings;
- bad spring damping;
- abrupt starts;
- abrupt stops;
- inconsistent durations;
- excessive overshoot;
- animation chains with dead time;
- layout popping;
- frame discontinuities.

Fix the architecture, not just individual values.

Group related elements.

For example:
profile header should move as a coherent group,
while avatar/text can have small internal offsets.

============================================================
21. BRAND COLOR
============================================================

BLUE IS THE ACCENT COLOR.

Find the exact blue from the real project.

Do not invent a new blue.

Do not introduce green.

Do not turn the promo into a green-accented visual language.

Use the actual NooLink blue for:
- important interactions;
- match;
- active states;
- connection lines;
- focus;
- highlights.

============================================================
22. PREVIOUS REFERENCE
============================================================

Use the provided reference video as a quality/motion reference.

Study:
- rhythm;
- composition;
- object scale;
- camera;
- transitions;
- depth;
- hierarchy.

Do NOT copy the reference's product.

REFERENCE = motion/art direction.

NOOLINK PROTOTYPE = product truth.

============================================================
23. BEFORE CODING
============================================================

Do not immediately modify the code.

First create:

docs/V4_MOTION_AUDIT.md

Include:

1. Five weakest current moments.
2. Why each feels static/cheap.
3. Exact replacement motion.
4. Which real UI components will be animated.
5. Which shared elements connect the scenes.
6. Camera path.
7. Frame ranges.
8. Easing strategy.

Then create:

docs/V4_SHOT_PLAN.md

For every shot:

TIME:
PURPOSE:
PRODUCT STATE:
FOCAL POINT:
CAMERA:
VISIBLE UI:
INDIVIDUAL ANIMATIONS:
SHARED ELEMENT:
TRANSITION:
EMOTIONAL PURPOSE:

============================================================
24. IMPORTANT — DO NOT OVER-EDIT
============================================================

Do not add animation to every pixel.

The goal is:
MORE LIFE,
not
MORE MOTION.

The eye should always know where to look.

At any moment there should be one primary focal point.

============================================================
25. RENDER / REVIEW LOOP
============================================================

After implementing the first pass:

1. Render at 60fps.
2. Watch the complete video.
3. Watch it at 0.5x.
4. Inspect every major transition frame-by-frame.
5. Compare UI against the actual prototype.
6. Verify exact blue.
7. Verify phone/UI scale.
8. Check for screenshot-like behavior.
9. Identify the three weakest moments.
10. Rebuild those moments.
11. Render again.

Do NOT stop after the first technically successful render.

============================================================
26. FINAL QUALITY TEST
============================================================

Ask:

Does it feel like a real product?
Does the UI feel alive?
Can I understand why the camera moves?
Can I understand what caused each transition?
Do screens transform into each other?
Are individual UI elements animated?
Is the phone merely a container for the experience?
Is the product design exact?
Is the accent BLUE?
Is the motion smooth at 60fps?
Does anything look like a screenshot being moved around?
Does anything feel like CapCut/Canva editing?
Does any transition exist only for decoration?

If the answer to the last two is YES:
REDESIGN THAT SHOT.

FINAL PRINCIPLE:

Do not make the video look more animated.

Make the PRODUCT look more alive.
