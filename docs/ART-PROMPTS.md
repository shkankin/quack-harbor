# Quack Harbor art prompts (Nano Banana / Gemini)

The game can load every picture below today, apart from Phase 2 at the end. Anything you skip keeps its built-in drawing.

## How to use

1. Do each character in one Gemini chat. Make its **first** pose, retry until you love it, then attach that picture to every later prompt for that character and add: *"Same character as the attached image: identical colors, proportions and outline. Only the pose changes."*
2. Save at full size. PNG is best; large JPEGs also worked for the duck.
3. In the game: Edit > Art Studio, pick the character and pose, upload. The green or magenta backdrop is removed and trimmed for you. Adjust Size and position next to the built-in art.
4. Tap **Download files**, then put the PNGs and `art.json` in a folder named `art` beside `index.html`.

**Order that pays off fastest:** duck, hippo, prank duck, gator, jelly, seal, walrus, octo. Finish a character before starting the next, because a half-done one reuses its first pose. Match the first duck's style everywhere.

## Duck (done, in `art/`)

### `duck-walk.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby yellow rubber-duck-like duckling (body #FFD23F, wing #F5B800, orange bill #FF8A1C, small orange feet), side view facing RIGHT, bare head with no hat. Pose: mid-waddle, one foot forward, cheerful and calm. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `duck-teeter.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby yellow rubber-duck-like duckling (body #FFD23F, wing #F5B800, orange bill #FF8A1C, small orange feet), side view facing RIGHT, bare head with no hat. Pose: wobbling on tiptoes, wings out for balance, wide panicked eyes. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `duck-hop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby yellow rubber-duck-like duckling (body #FFD23F, wing #F5B800, orange bill #FF8A1C, small orange feet), side view facing RIGHT, bare head with no hat. Pose: leaping through the air, wings up, beak open, excited and scared. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `duck-swim.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby yellow rubber-duck-like duckling (body #FFD23F, wing #F5B800, orange bill #FF8A1C, small orange feet), side view facing RIGHT, bare head with no hat. Pose: sitting low as if floating, feet hidden, slightly worried look. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `duck-happy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby yellow rubber-duck-like duckling (body #FFD23F, wing #F5B800, orange bill #FF8A1C, small orange feet), side view facing RIGHT, bare head with no hat. Pose: joyful, eyes closed in happy arcs, wings raised. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

## Duck animations

Your five finished pictures are frame 1 of their animations and stay in the game. These add the missing frames and poses. Recoloring applies to them too, so the 25 pals get every animation.

- **One sheet works too** (tested with `duck-sheet`): all poses in one flat-green 16:9 picture, evenly spaced, nothing touching. Claude cuts and lines them up. Use single pictures to redo a pose.
- Attach the picture named in each prompt's heading. Save using the name shown (PNG or JPEG) next to the first five.
- Finish a whole animation before adding it. Any missing one keeps today's pose.
- Reject a frame if the head or body changed size, or the outline got thicker or thinner.

### Waddle (done)

**`duck-walk-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: both feet flat on the ground close together, body a touch higher, mid-step. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-walk-3`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: the opposite step: the far foot is planted and the near foot is lifted and swinging forward. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Happy flap (done)

**`duck-happy-2`** (attach `duck-happy.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: both wings straight out to the sides at shoulder height, halfway through a flap. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-happy-3`** (attach `duck-happy.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: both wings swept down low beside the body, at the bottom of a flap, beak open in a laugh. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Leap (done, from `duck-sheet`)

**`duck-hop-2`** (attach `duck-hop.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: both wings swept downward for the next flap, feet tucked back. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Teeter (done, from `duck-sheet`)

**`duck-teeter-2`** (attach `duck-teeter.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: body in the same place, but the wings swap: the near wing is now high, the far wing low, one foot lifted, eyes looking down. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Waiting for rescue (done, from `duck-sheet`)

**`duck-swim-2`** (attach `duck-swim.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: beak open in a small worried quack, near wing slightly raised, eyes looking up for help. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Happy float (pals) (done, from `duck-sheet`)

**`duck-float-1`** (attach `duck-swim.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: a cheerful relaxed smile, eyebrow relaxed and curved up, no worry at all. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-float-2`** (attach `duck-swim.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: a cheerful open-beak quack, happy eyes, tail feathers flicked up. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Run (done, from `duck-sheet`)

**`duck-run-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: sprinting: legs stretched wide apart front and back, wings swept back, determined excited grin. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-run-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: sprinting: both legs gathered under the body mid-stride, wings swept back, determined excited grin. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Wave hello (done, from `duck-sheet`)

**`duck-wave-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, near wing raised high in a hello wave, big smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-wave-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, near wing raised but tilted outward at the other end of the wave, big smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Yawn (done, from `duck-sheet`)

**`duck-yawn-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, eyes half closed, beak just starting to open. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-yawn-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, eyes squeezed shut, beak wide open in a huge yawn, small tongue showing. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-yawn-3`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, sleepy half-open eyes, beak closed in a content smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Stretch (done, from `duck-sheet`)

**`duck-stretch-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet, both wings folded in tight, eyes closed, shoulders scrunched. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-stretch-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on tiptoes, both wings stretched up and out as far as they go, eyes closed, blissful smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Sleep (done, from `duck-sheet`)

**`duck-sleep-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet fast asleep, eye closed in a soft downward curve, head drooping slightly, tiny smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-sleep-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing on both feet fast asleep, chest puffed up on an in-breath, eye closed, tiny smile. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

### Dizzy (done, from `duck-sheet`)

**`duck-dizzy-1`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing unsteadily, eye drawn as a spiral, wobbly wavy beak line, wings drooping, head tilted left. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

**`duck-dizzy-2`** (attach `duck-walk.jpeg`)

```text
Edit the attached image. Keep the exact same duckling: identical colors, outline thickness, shading, head size, body size, camera angle, and position in the square frame, facing right. It is one frame of an animation, so anything not mentioned must not move. Change only the pose: standing unsteadily, eye drawn as a spiral, tongue poking out, wings drooping, head tilted right. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, motion lines, symbols, text, hat or extra objects.
```

## Prank Duck

### `prank-sheet` (done; all poses, attach `duck-walk`)

```text
Create one sprite sheet of a brand-new character: a mischievous MECHANICAL WIND-UP TIN TOY DUCK. The attached duckling is only a guide for drawing style (thick even outline, smooth cel shading, glossy highlight from the upper left) and overall size. The new character must look obviously different from it at a glance: a machine, not a living duckling. No feathers, no fluff, no yellow body.

THE TOY DUCK: body and head made of shiny tomato-red tin (#FF5A4E) with visible panel seams and round silver rivets. The head sits on a short coiled silver SPRING neck. Big round glowing pale-yellow lamp eyes in silver rims, with metal shutter eyelids. A hinged orange metal beak with a visible bolt. Stubby hinged red metal wings. A round pink painted circle on the cheek. Two chunky dark-gray wheels with silver hubs instead of feet. MOST IMPORTANT: a very large golden butterfly-shaped WIND-UP KEY on a short golden rod sticks straight out of the middle of its back, on the left side of the image. The key is about half as tall as the body, always fully visible, never hidden by a wing. Dark maroon outline (#5A1420).

LAYOUT: wide 16:9 image with exactly 15 toy ducks, evenly spaced in 3 rows of 5. Identical character, colors, scale and key size in every cell, side view facing RIGHT, centered in its own invisible cell. Leave a wide empty gap around every toy duck, so no key, wing or wheel touches a neighbor or the image edge. In each row, wheels rest on the same level unless the pose is in midair or floating.

ROW 1, left to right. Cells 1 to 4 are one looping animation: same body, same position, same sly sideways grin with half-shut eyelids. Only the key and the wheel spokes turn:
1. Rolling, key seen flat-on, at its widest
2. Rolling, key turned partway, so it looks half as wide from top to bottom
3. Rolling, key seen edge-on, a thin golden bar
4. Rolling, key turned partway the other way, half as wide from top to bottom
5. Just switched on: eyes wide and bright, head sprung upward on a stretched neck spring, cheeky open-beak grin

ROW 2, left to right:
1. Wobbling, tipped back on the rear wheel, wings out, fake worried face
2. Wobbling, tipped forward on the front wheel, wings out, fake worried face
3. Leaping in midair, neck spring stretched, wings up, beak open in a laugh
4. Floating like a bath toy, wheels hidden, flat smooth bottom, sly grin
5. Floating, wheels hidden, tilted backward and sinking, eyes wide, beak in a small round "uh-oh"

ROW 3, left to right:
1. Giggling, eyes shut in happy arcs, one wing covering the beak
2. Straining, body slightly swollen, cheeks puffed, eyes squeezed, rivets bulging
3. About to burst, body very round and swollen, neck spring fully stretched, eyes huge, beak wide open
4. Tossed through the air, tumbling, wings and wheels flailing, shocked face
5. Broken down: spiral eyes, head drooping sideways on a floppy spring, key bent, one small coil spring poking out of the body

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the toy. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, smoke, sparks, loose screws, motion lines, hats or extra objects. Only the 15 toy ducks.
```

## Hippo (also boss Big Bubba) (done, in `art/`)

### `hippo-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a round lavender-purple hippo (#A88BE0) with small ears, a wide lilac muzzle and two blunt teeth, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `hippo-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a round lavender-purple hippo (#A88BE0) with small ears, a wide lilac muzzle and two blunt teeth, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `hippo-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a round lavender-purple hippo (#A88BE0) with small ears, a wide lilac muzzle and two blunt teeth, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `hippo-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a round lavender-purple hippo (#A88BE0) with small ears, a wide lilac muzzle and two blunt teeth, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `hippo-sneak.png` (done)

```text
Edit the attached image. Keep the exact same hippo: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the wide muzzle stays closed with one corner of the mouth pulled up, and both ears are tipped forward. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, symbols, text or extra objects.
```

### `hippo-sheet` (done, all poses; attach `hippo-peek` and `hippo-pop`)

```text
Create one sprite sheet of the exact purple hippo in the attached images. Same character in every pose: identical lavender and pink colors, thick dark purple outline, shading, ear shape, head size, body size and proportions. The first attached image is the closed-mouth reference, the second is the open-mouth reference. Do not redesign the hippo.

LAYOUT: wide 16:9 image with exactly 15 hippos, evenly spaced in 3 rows of 5. Every hippo is drawn at the same scale, facing the viewer, centered in its own invisible cell. Show the head, shoulders and upper chest. The bottom of each chest is a complete smooth rounded curve with the same thick outline, like a rounded bust, never cut off flat. Leave a wide empty gap around every hippo, so nothing touches a neighbor or the image edge. The head and shoulders stay in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. Surprised, eyes wide, eyebrows high, tiny round open mouth

ROW 2, left to right:
1. Sneaky, half-closed eyes, sly closed-mouth grin, one eyebrow raised
2. Same as 1, but eyes looking sideways and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Mouth half open, excited eyes, about to chomp
5. Mouth open as wide as possible in a huge happy CHOMP, two big square teeth and tongue showing

ROW 3, left to right:
1. Chewing, mouth closed, both cheeks bulging, eyes closed in happy arcs
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, ears drooping, tiny smile
4. Dizzy, spiral eyes, wavy mouth, head tilted to the left
5. Dizzy, spiral eyes, tongue hanging out, head tilted to the right

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, bubbles, stars, Z letters, motion lines, hats, crowns or props. Only the 15 hippos.
```

## Gator (also boss Gator King)

### `gator-sheet` (done; all poses, attach `hippo-sheet`; replaces the single prompts below)

```text
Create one sprite sheet of a brand-new character: a chunky, friendly cartoon alligator. The attached image is a finished hippo sheet from the same game. Match its drawing style exactly (thick even dark outline, smooth cel shading, soft shadow, glossy highlight from the upper left) and match its layout exactly (same grid, same spacing, same character size, same bust shape). Do not draw the hippo.

THE ALLIGATOR: bright leaf green (#4DB658) with a paler yellow-green belly and lower jaw, very dark green outline (#17401F), two big round eyes sitting in raised bumps on top of the head, a broad rounded snout pointing at the viewer with two nostrils, small rounded white teeth, a few soft bumps along the top of the head. Cute and silly, never scary. The mouth interior and tongue are warm coral red, never pink or purple.

LAYOUT: wide 16:9 image with exactly 15 alligators, evenly spaced in 3 rows of 5. Identical character, colors and scale in every cell, facing the viewer, centered in its own invisible cell. Show the head, shoulders and upper chest. The bottom of each chest is a complete smooth rounded curve with the same thick outline, like a rounded bust, never cut off flat. Leave a wide empty gap around every alligator, so nothing touches a neighbor or the image edge. The head and shoulders stay in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. Surprised, eyes wide, eyebrows high, small round open mouth

ROW 2, left to right:
1. Sneaky, half-closed eyes, long sly closed-mouth grin with a few teeth showing, one eyebrow raised
2. Same as 1, but eyes looking to the right side of the image and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Mouth half open, excited eyes, about to snap
5. Mouth open as wide as possible in a huge happy SNAP, rounded teeth and tongue showing

ROW 3, left to right:
1. Chewing, mouth closed, both cheeks bulging, eyes closed in happy arcs
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, tiny smile
4. Dizzy, spiral eyes, wavy mouth, head tilted to the left
5. Dizzy, spiral eyes, tongue hanging out, head tilted to the right

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on the alligator. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, bubbles, stars, Z letters, motion lines, hats, crowns or props. Only the 15 alligators.
```

### `gator-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chunky bright green alligator (#4DB658) with raised eye bumps, a broad snout and small rounded white teeth, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure magenta #FF00FF, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `gator-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chunky bright green alligator (#4DB658) with raised eye bumps, a broad snout and small rounded white teeth, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure magenta #FF00FF, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `gator-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chunky bright green alligator (#4DB658) with raised eye bumps, a broad snout and small rounded white teeth, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure magenta #FF00FF, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `gator-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chunky bright green alligator (#4DB658) with raised eye bumps, a broad snout and small rounded white teeth, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure magenta #FF00FF, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `gator-sneak.png` (attach your `gator-peek` picture)

```text
Edit the attached image. Keep the exact same alligator: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the snout stays closed in a long sly grin with a few small rounded teeth showing, and the raised eye bumps are lowered. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure magenta #FF00FF, edge to edge. No shadow, water, symbols, text or extra objects.
```

## Jelly

### `jelly-sheet` (done; all poses, attach `hippo-sheet`; replaces the single prompts below)

```text
Create one sprite sheet of a brand-new character: a chubby, friendly gummy-candy jellyfish. The attached image is a finished hippo sheet from the same game. Match its drawing style exactly (thick even dark outline, smooth cel shading, soft shadow, glossy highlight from the upper left) and match its layout exactly (same grid, same spacing, same character size). Do not draw the hippo.

THE JELLYFISH: a big, wide, glossy dome head in coral red (#F0587A), like a shiny gummy sweet, with a soft scalloped frill along the bottom edge and five short, thick, wavy tentacles below it. Very dark raspberry outline (#5E1230). Two big round eyes set just above the middle of the whole character, small friendly eyebrows, a small mouth below them. Solid and opaque, never see-through. Cute and silly, never scary. The mouth interior is dark berry red with a peach tongue.

LAYOUT: wide 16:9 image with exactly 15 jellyfish, evenly spaced in 3 rows of 5. Identical character, colors and scale in every cell, facing the viewer, centered in its own invisible cell. The dome is about as wide as the hippo's head. Show the whole jellyfish, dome and tentacles, with every tentacle ending in a complete rounded tip, never cut off. Leave a wide empty gap around every jellyfish, so nothing touches a neighbor or the image edge. The body stays in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. Surprised, eyes wide, eyebrows high, small round open mouth, tentacles sticking straight out

ROW 2, left to right:
1. Sneaky, half-closed eyes, small crooked closed-mouth smirk, one eyebrow raised, tentacle tips curled inward
2. Same as 1, but eyes looking to the right side of the image and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Mouth half open, excited eyes, about to gulp
5. Mouth open as wide as possible in a huge happy BLOOP, tongue showing, no teeth

ROW 3, left to right:
1. Chewing, mouth closed, both cheeks bulging, eyes closed in happy arcs
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, tentacles hanging limp, tiny smile
4. Dizzy, spiral eyes, wavy mouth, dome tilted to the left, tentacles tangled
5. Dizzy, spiral eyes, tongue hanging out, dome tilted to the right, tentacles tangled

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the jellyfish. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, bubbles, stars, Z letters, motion lines, hats, crowns or props. Only the 15 jellyfish.
```

### `jelly-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a coral-red gummy jellyfish (#F0587A) with a glossy dome head and short wavy tentacles, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `jelly-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a coral-red gummy jellyfish (#F0587A) with a glossy dome head and short wavy tentacles, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `jelly-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a coral-red gummy jellyfish (#F0587A) with a glossy dome head and short wavy tentacles, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `jelly-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a coral-red gummy jellyfish (#F0587A) with a glossy dome head and short wavy tentacles, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `jelly-sneak.png` (attach your `jelly-peek` picture)

```text
Edit the attached image. Keep the exact same jellyfish: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the mouth is a small crooked smirk, the dome is squashed slightly lower as if crouching, and the tentacle tips curl inward. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, symbols, text or extra objects.
```

## Seal

### `seal-sheet` (done; all poses, attach `hippo-sheet`; replaces the single prompts below)

```text
Create one sprite sheet of a brand-new character: a chubby, friendly baby seal. The attached image is a finished hippo sheet from the same game. Match its drawing style exactly (thick even dark outline, smooth cel shading, soft shadow, glossy highlight from the upper left) and match its layout exactly (same grid, same spacing, same character size). Do not draw the hippo.

THE SEAL: a smooth, very round blue-gray seal pup (#9FB2C4) with a paler belly, very dark navy outline (#22304A), two big round shiny eyes set above the middle of the head, small friendly eyebrows, a puffy white two-part muzzle, a small rounded dark navy nose, three short whiskers on each side and small round flippers at the shoulders held close to the body. No ears, no tusks. Cute and silly, never scary. The mouth interior is dark red with a pink tongue.

LAYOUT: wide 16:9 image with exactly 15 seals, evenly spaced in 3 rows of 5. Identical character, colors and scale in every cell, facing the viewer, centered in its own invisible cell. Show the head, shoulders and upper chest. The bottom of each chest is a complete smooth rounded curve with the same thick outline, like a rounded bust, never cut off flat. Leave a wide empty gap around every seal, so nothing touches a neighbor or the image edge. The body stays in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. Surprised, eyes wide, eyebrows high, small round open mouth, whiskers standing out straight

ROW 2, left to right:
1. Sneaky, half-closed eyes, small cheeky closed-mouth smirk, one eyebrow raised
2. Same as 1, but eyes looking to the right side of the image and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Mouth half open, excited eyes, about to bark
5. Mouth open as wide as possible in a huge happy ARF, two tiny rounded teeth and tongue showing

ROW 3, left to right:
1. Chewing, mouth closed, both cheeks bulging, eyes closed in happy arcs
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, whiskers drooping, tiny smile
4. Dizzy, spiral eyes, wavy mouth, head tilted to the left
5. Dizzy, spiral eyes, tongue hanging out, head tilted to the right

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the seal. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, bubbles, stars, Z letters, motion lines, hats, crowns or props. Only the 15 seals.
```

### `seal-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby blue-grey seal pup (#9FB2C4) with whiskers, a white muzzle and a small black nose, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `seal-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby blue-grey seal pup (#9FB2C4) with whiskers, a white muzzle and a small black nose, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `seal-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby blue-grey seal pup (#9FB2C4) with whiskers, a white muzzle and a small black nose, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `seal-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a chubby blue-grey seal pup (#9FB2C4) with whiskers, a white muzzle and a small black nose, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `seal-sneak.png` (attach your `seal-peek` picture)

```text
Edit the attached image. Keep the exact same seal pup: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the mouth is a small cheeky smirk, the whiskers point forward, and the chin is tucked down. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, symbols, text or extra objects.
```

## Sneezy Walrus (boss)

### `walrus-sheet` (done; all poses, attach `hippo-sheet`; replaces the single prompts below)

```text
Create one sprite sheet of a brand-new character: a big, chubby, friendly walrus with a cold. The attached image is a finished hippo sheet from the same game. Match its drawing style exactly (thick even dark outline, smooth cel shading, soft shadow, glossy highlight from the upper left) and match its layout exactly (same grid, same spacing, same character size, same bust shape). Do not draw the hippo.

THE WALRUS: warm brown (#A9805E) with a paler tan belly, very dark brown outline (#3A2416), two big round eyes set above the middle of the head, thick bushy dark brown eyebrows, a big puffy tan two-part muzzle with short whisker bristles, a round rosy-red runny-looking nose, and two smooth cream tusks pointing down with rounded tips. No ears. Cute and silly, never scary. The mouth interior is dark red with a pink tongue.

LAYOUT: wide 16:9 image with exactly 15 walruses, evenly spaced in 3 rows of 5. Identical character, colors and scale in every cell, facing the viewer, centered in its own invisible cell. Show the head, shoulders and upper chest. The bottom of each chest is a complete smooth rounded curve with the same thick outline, like a rounded bust, never cut off flat. The tusks are always complete and visible. Leave a wide empty gap around every walrus, so nothing touches a neighbor or the image edge. The body stays in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. About to sneeze "AH... AH...": head tipped slightly back, eyes half shut and watery, nostrils flared, mouth open in a round gasp, cheeks puffed

ROW 2, left to right:
1. Sneaky, half-closed eyes, sly closed-mouth grin, one bushy eyebrow raised
2. Same as 1, but eyes looking to the right side of the image and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Laughing happily, eyes closed in happy arcs, mouth open in a big smile
5. Mouth open as wide as possible in a huge silly roar, eyes excited, tongue showing

ROW 3, left to right:
1. Giant sneeze "CHOO!": eyes squeezed shut, head thrust forward and slightly lower, mouth blasting wide open, whiskers and cheeks blown outward, no droplets
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, whiskers drooping, tiny smile
4. Dizzy, spiral eyes, wavy mouth, head tilted to the left
5. Dizzy, spiral eyes, tongue hanging out, head tilted to the right

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the walrus. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, droplets, bubbles, stars, Z letters, motion lines, hats, scarves, crowns or props. Only the 15 walruses.
```

### `walrus-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a big cocoa-brown walrus (#A9795A) with a bristly mustache, two rounded ivory tusks and a rosy nose, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `walrus-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a big cocoa-brown walrus (#A9795A) with a bristly mustache, two rounded ivory tusks and a rosy nose, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `walrus-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a big cocoa-brown walrus (#A9795A) with a bristly mustache, two rounded ivory tusks and a rosy nose, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `walrus-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a big cocoa-brown walrus (#A9795A) with a bristly mustache, two rounded ivory tusks and a rosy nose, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `walrus-sneak.png` (attach your `walrus-peek` picture)

```text
Edit the attached image. Keep the exact same walrus: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the mustache is lifted on one side by a smirk, the tusks stay in exactly the same place, and the cheeks are puffed. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, symbols, text or extra objects.
```

## Gummy Octo (boss)

### `octo-sheet` (done; all poses, attach `hippo-sheet`; replaces the single prompts below)

```text
Create one sprite sheet of a brand-new character: a big, chubby, friendly gummy-candy octopus. The attached image is a finished hippo sheet from the same game. Match its drawing style exactly (thick even dark outline, smooth cel shading, soft shadow, glossy highlight from the upper left) and match its layout exactly (same grid and spacing). Do not draw the hippo.

THE OCTOPUS: a tall, round, glossy balloon-shaped head in bright bubblegum pink (#FF7AC0), like a shiny gummy sweet, with a few lighter pink round spots on top. Very dark plum outline (#4A1038). Two big round eyes set just above the middle of the whole character, small friendly eyebrows, a small mouth below them. Exactly six thick, chunky tentacles spread out from under the head, curling up at the tips, with pale pink round suckers on their undersides. Solid and opaque, never see-through. No frill or skirt; it must not look like a jellyfish. Cute and silly, never scary. The mouth interior is dark berry red with a peach tongue.

LAYOUT: wide 16:9 image with exactly 15 octopuses, evenly spaced in 3 rows of 5. Identical character, colors and scale in every cell, facing the viewer, centered in its own invisible cell. Including its tentacles, each octopus is about 15% wider than the hippo and the same height. Show the whole octopus, with every tentacle ending in a complete rounded tip, never cut off. Leave a clear empty gap around every octopus, so no tentacle touches a neighbor or the image edge. The head stays in the same position in every cell; only the face changes unless stated.

ROW 1, left to right:
1. Calm and friendly, mouth closed, eyes open, looking straight ahead
2. Same as 1, but both eyes closed in a blink
3. Same as 1, but eyes looking to the left side of the image
4. Same as 1, but eyes looking to the right side of the image
5. Surprised, eyes wide, eyebrows high, small round open mouth

ROW 2, left to right:
1. Sneaky, half-closed eyes, small crooked closed-mouth smirk, one eyebrow raised, two front tentacle tips touching like a schemer
2. Same as 1, but eyes looking to the right side of the image and a wider mischievous grin
3. Playfully grumpy, eyebrows angled down, cheeks puffed, mouth closed
4. Mouth half open, excited eyes, tentacles beginning to lift
5. Mouth open as wide as possible in a huge happy shout, tongue showing, no teeth, tentacles raised at the sides

ROW 3, left to right:
1. Chewing, mouth closed, both cheeks bulging, eyes closed in happy arcs
2. Giant sleepy yawn, mouth wide open, eyes squeezed shut
3. Fast asleep, eyes closed in soft downward curves, tentacles limp, tiny smile
4. Dizzy, spiral eyes, wavy mouth, head tilted to the left
5. Dizzy, spiral eyes, tongue hanging out, head tilted to the right

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the octopus. No text, labels, numbers, title, grid lines, boxes, panels, checkerboard, shadows, water, splashes, ink, bubbles, stars, Z letters, motion lines, hats, crowns or props. Only the 15 octopuses.
```

### `octo-peek.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a large bubblegum-pink octopus (#FF7AC0) with a glossy round head and eight curly tentacles, front view, head and shoulders, no crown. Pose: calm, mouth closed, curious eyes looking ahead. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `octo-pop.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a large bubblegum-pink octopus (#FF7AC0) with a glossy round head and eight curly tentacles, front view, head and shoulders, no crown. Pose: surprise pop-up, mouth wide open in a big silly CHOMP, playful and not scary. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `octo-sleep.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a large bubblegum-pink octopus (#FF7AC0) with a glossy round head and eight curly tentacles, front view, head and shoulders, no crown. Pose: fast asleep, eyes closed, gentle smile. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `octo-dizzy.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a large bubblegum-pink octopus (#FF7AC0) with a glossy round head and eight curly tentacles, front view, head and shoulders, no crown. Pose: dizzy, spiral eyes, wobbly mouth, tongue slightly out. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `octo-sneak.png` (attach your `octo-peek` picture)

```text
Edit the attached image. Keep the exact same octopus: identical colors, outline thickness, shading, head size, body size, front view, and position in the square frame. Anything not mentioned must not move. Change only the expression to playful and sneaky: eyelids half lowered, both pupils looking slightly to the right, one eyebrow raised and the other low; the mouth is a small crooked smirk, and two front tentacle tips are touching each other like a schemer rubbing their hands together. Mischievous and funny for small children, never angry or scary. No crown. Keep the background perfectly flat solid pure green #00FF00, edge to edge. No shadow, water, symbols, text or extra objects.
```

## Scenery and hats (attach `hippo-sheet` as the style guide)

These need drawing code before the game can load them. Claude adds that when a sheet arrives.

### `harbor-sheet`

```text
Create one sprite sheet of scenery for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 15 separate objects, evenly spaced in 3 rows of 5, each centered in its own invisible cell and filling about 80% of it. Straight-on front view, seen very slightly from above. Every object is complete, with a dark outline all the way around it. Leave a wide empty gap around every object, so nothing touches a neighbor or the image edge.

ROW 1: five cozy seaside cottages. All five have exactly the same shape, size and position: a wide low cottage, a big rounded sloping roof wider than the walls, a small chimney on the right, one window on each side, and one plain closed dark-brown round-topped door exactly in the center, reaching the very bottom edge. The door is one sixth of the cottage's width. Nothing stands in front of the door. Only the colors change:
1. Peach walls, coral red roof
2. Pale blue walls, bright blue roof
3. Cream walls, golden yellow roof
4. Pale green walls, leaf green roof
5. White walls, turquoise roof

ROW 2, left to right:
1. Round fluffy leafy tree with a short trunk
2. Round leafy bush with small yellow and white flowers
3. Palm tree with two coconuts
4. Small clump of red, yellow and white daisies
5. Small tuft of grass

ROW 3, left to right:
1. Open beach umbrella with red and white stripes on a pole
2. Rolled-out blue and white striped beach towel with a small beach ball on it
3. Sandcastle with three towers and a small red flag
4. Cheerful orange starfish, no face
5. Round red and white striped floating buoy with a small light on top

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any object. No ground, sand, grass patches, shadows on the ground, water, sky, text, labels, numbers, grid lines, boxes, characters or faces. Only the 15 objects.
```

### `swamp-sheet`

```text
Create one sprite sheet of scenery for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 15 separate objects, evenly spaced in 3 rows of 5, each centered in its own invisible cell and filling about 80% of it. Straight-on front view, seen very slightly from above, unless stated. Every object is complete, with a dark outline all the way around it. Leave a wide empty gap around every object, so nothing touches a neighbor or the image edge.

ROW 1: five friendly swamp huts. All five have exactly the same shape, size and position: a wide low wooden plank hut on two very short stilts, a tall rounded thatched roof wider than the walls, one round glowing yellow window on the right, and one plain closed dark-brown round-topped door exactly in the center, reaching the very bottom edge. The door is one sixth of the hut's width. Nothing stands in front of the door. Only the thatch color changes:
1. Moss green thatch
2. Golden straw thatch
3. Dark forest green thatch
4. Warm reddish-brown thatch
5. Yellow-green thatch

ROW 2, left to right:
1. Chubby swamp tree with a thick trunk and hanging moss
2. Clump of five cattails with brown tops
3. Leafy fern bush
4. Cluster of three red mushrooms with white spots
5. Cluster of three orange mushrooms with white spots

ROW 3, left to right:
1. Large round green lily pad with one notch, seen from above at an angle
2. Same lily pad with a white and yellow water lily flower on it
3. Long floating log lying horizontally, with moss patches and a cut end showing rings, about four times as long as it is tall
4. Rounded gray rock with moss on top
5. Short wooden post with a glowing yellow lantern

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any object. No ground, mud, grass patches, shadows on the ground, water, sky, text, labels, numbers, grid lines, boxes, characters or faces. Only the 15 objects.
```

### `candy-sheet`

```text
Create one sprite sheet of scenery for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 15 separate objects, evenly spaced in 3 rows of 5, each centered in its own invisible cell and filling about 80% of it. Straight-on front view, seen very slightly from above. Every object is complete, with a dark outline all the way around it. Leave a wide empty gap around every object, so nothing touches a neighbor or the image edge.

ROW 1: five gingerbread houses. All five have exactly the same shape, size and position: a wide low gingerbread cottage with white icing trim, a big rounded frosting roof wider than the walls with white icing dripping along its edge and a few round candy buttons, one icing-framed window on each side, and one plain closed chocolate-brown round-topped door exactly in the center, reaching the very bottom edge. The door is one sixth of the house's width. Nothing stands in front of the door. Only the frosting color changes:
1. Hot pink frosting
2. Sky blue frosting
3. Orange frosting
4. Purple frosting
5. Lemon yellow frosting

ROW 2, left to right:
1. Large round swirl lollipop, red and white, on a white stick
2. Large round swirl lollipop, blue and white, on a white stick
3. Large round swirl lollipop, purple and white, on a white stick
4. Cluster of three sugary gumdrops: red, yellow and blue
5. Red and white striped candy cane

ROW 3, left to right:
1. Cupcake with pink frosting and a cherry
2. Fat white marshmallow
3. Fat pale pink marshmallow
4. Pink frosted donut with sprinkles, standing up
5. Two wrapped candies, one orange and one purple

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green or mint on any object. No ground, shadows on the ground, water, sky, loose sprinkles, text, labels, numbers, grid lines, boxes, characters or faces. Only the 15 objects.
```

### `frosty-sheet`

```text
Create one sprite sheet of scenery for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character. Use a dark blue outline.

LAYOUT: wide 16:9 image with exactly 15 separate objects, evenly spaced in 3 rows of 5, each centered in its own invisible cell and filling about 80% of it. Straight-on front view, seen very slightly from above, unless stated. Every object is complete, with a dark blue outline all the way around it. Leave a wide empty gap around every object, so nothing touches a neighbor or the image edge.

ROW 1: five cozy igloos. All five have exactly the same shape, size and position: a wide rounded igloo of white and pale blue snow blocks, a low rounded entrance arch in the center, and one plain closed dark-blue round-topped door inside the arch, exactly in the center, reaching the very bottom edge. The door is one sixth of the igloo's width. Nothing stands in front of the door. A small flag on top and a knitted garland around the dome change color:
1. Red
2. Bright blue
3. Golden yellow
4. Orange
5. Leaf green

ROW 2, left to right:
1. Tall chubby pine tree covered in snow
2. Small round pine tree covered in snow
3. Jolly snowman with a carrot nose, simple coal eyes and a red scarf
4. Cluster of pale blue ice crystals
5. Snowy round bush with red berries

ROW 3, left to right:
1. Wide flat floating slab of ice lying horizontally, snowy on top, about four times as long as it is tall
2. Small chunky floating piece of ice
3. Gray rock with a thick cap of snow
4. Small red wooden sled
5. Short wooden post with a glowing yellow lantern and snow on top

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any object. No ground, snow patches, falling snow, shadows on the ground, water, sky, text, labels, numbers, grid lines, boxes, characters or animals. Only the 15 objects.
```

### `hats-sheet`

```text
Create one sprite sheet of hats for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character or any head.

LAYOUT: wide 16:9 image with exactly 21 separate hats, evenly spaced in 3 rows of 7, each centered in its own invisible cell and filling about 75% of it. Straight-on front view, level, not tilted, left and right sides balanced. Each hat is shown empty, as if resting on an invisible round head of the same size in every cell. Every hat is complete, with a dark outline all the way around it. Leave a wide empty gap around every hat, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Navy blue boat captain's cap with a white band and a gold anchor badge
2. Cone party hat with red and yellow stripes and a blue pompom
3. Puffy white chef's hat
4. White bunny ears with peach insides on a thin white headband
5. Flower crown of red, yellow, white and blue flowers with green leaves
6. Black pirate hat with gold trim and a friendly smiling skull
7. Brown cowboy hat with a dark band

ROW 2, left to right:
1. Gold royal crown with red, blue and green jewels
2. Silver viking helmet with two cream horns
3. Beanie cap with red, yellow, blue and green panels and a yellow propeller on top
4. Royal blue wizard hat with a bent tip and gold stars
5. Golden spiral unicorn horn on a thin white headband with two small white ears
6. Orange knitted beanie with a white pompom
7. Bright blue baseball cap with the brim facing forward

ROW 3, left to right:
1. Tall black top hat with a red band
2. Red firefighter helmet with a gold badge
3. Delicate silver tiara with a light blue gem
4. Glowing golden halo ring, floating, seen slightly from above
5. Green frog hat with two big round frog eyes on top
6. Green dinosaur hood with orange spikes along the top and two small white teeth on the brim
7. Navy admiral's bicorne hat with gold trim and a white feather

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any hat. No heads, faces, hair, mannequins, shadows on the ground, text, labels, numbers, grid lines or boxes. Only the 21 hats.
```

## Phase 2: needs small code hooks first

The game cannot load these yet. Hold them until the hooks exist.

### `squawk.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: Captain Squawk, a grumpy white seagull pirate captain with grey wings, a black eye patch and a black captain's hat with gold trim and a white fish-bone emblem, side view facing LEFT, beak open mid-shout. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `pirate-ship.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a storybook wooden pirate ship, side view with the bow pointing LEFT, cream sails with a black fish-bone emblem, red stripe, gold trim, three cannon ports, no crew. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `bubba.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: boss Big Bubba, a huge purple hippo with full round shoulders, crossed arms and a cranky pout, front view. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `gator-king.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: boss Gator King, a big proud green alligator with a scaly cream chest and a smug grin, front view. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure magenta #FF00FF, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```
