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

### `harbor-sheet` (done)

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

### `swamp-sheet` (done)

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

### `candy-sheet` (done)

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

### `frosty-sheet` (done)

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

### `hats-sheet` (done)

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

## Boats, items, costumes and pirates (attach `hippo-sheet` as the style guide)

### `boats-sheet` (done)

```text
Create one sprite sheet of toy boats for a children's game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, glossy highlight, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 15 separate boats, evenly spaced in 3 rows of 5, each centered in its own invisible cell and filling about 80% of the cell's width. Every boat is seen from DIRECTLY ABOVE, a flat bird's-eye view, perfectly horizontal, with the bow pointing RIGHT. You see the open inside of the boat, never its side. All 15 have the same size and the same basic outline: a chubby rowboat with a wide rounded stern on the left and a softly pointed bow on the right, 1.75 times as long as it is wide, with a thick rim and a wide, empty, plain floor. Top and bottom halves mirror each other. Every boat is complete, with a dark outline all the way around it. Leave a wide empty gap around every boat.

ROW 1, left to right:
1. Cherry red hull, cream rim
2. Sunny yellow hull, cream rim
3. Bright blue hull, pale blue rim
4. Mint green hull, pale mint rim
5. Black pirate boat with a gold rim

ROW 2, left to right:
1. Rainbow stripes: red, orange, yellow, green, blue, with a white rim
2. Shiny polished gold
3. Watermelon: green striped rind hull, red floor with black seeds
4. Banana: yellow peel hull, brown tips at both ends, cream floor
5. Pumpkin: orange ridged hull, green stem at the bow

ROW 3, left to right:
1. Yellow rubber duck: small duck head seen from above at the bow, small tail at the stern
2. Taco: golden shell hull with lettuce and tomato peeking out all along the rim
3. Green dragon boat: scaly hull, gold rim, small friendly dragon head at the bow
4. Wooden canoe with plank lines and a tan rim
5. Pirate galleon: dark wood planks, gold trim, tiny cannons along both sides

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any boat. No water, wake, shadows, oars, sails, passengers, text, labels, numbers, grid lines or boxes. Only the 15 boats.
```

### `boatstwo-sheet` (done)

```text
Create one sprite sheet of toy boats for a children's game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, glossy highlight, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 10 separate boats, evenly spaced in 2 rows of 5, each centered in its own invisible cell and filling about 80% of the cell's width. Every boat is seen from DIRECTLY ABOVE, a flat bird's-eye view, perfectly horizontal, with the bow pointing RIGHT. You see the open inside of the boat, never its side. All 10 have the same size and the same basic outline: a chubby rowboat with a wide rounded stern on the left and a softly pointed bow on the right, 1.75 times as long as it is wide, with a thick rim and a wide, empty, plain floor. Top and bottom halves mirror each other. Every boat is complete, with a dark outline all the way around it. Leave a wide empty gap around every boat.

ROW 1, left to right:
1. Bubblegum pink hull, pale pink rim
2. Cupcake: pink frosting hull with colorful sprinkles, white rim
3. Galaxy: deep purple and blue hull with tiny stars, lavender rim
4. White teacup: small pink flowers on the hull, lavender rim, a cup handle at the stern
5. Disco ball: silver mirror tiles all over the hull, white rim

ROW 2, left to right:
1. Fluffy white cloud: puffy cloud shapes all around the hull
2. White bathtub with four small gold feet, soap bubbles along the rim
3. White sneaker: red stripes, laces across the bow, a pale gray floor
4. Friendly gray-blue shark: two eyes and a smile at the bow, small fins on both sides, a tail at the stern
5. Pizza: golden crust hull with melted cheese and pepperoni on the rim, plain cheese floor

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green or mint on any boat. No water, wake, shadows, oars, sails, passengers, text, labels, numbers, grid lines or boxes. Only the 10 boats.
```

### `boatsthree-sheet` (done; attach `boats-sheet`)

```text
Create one sprite sheet of toy boats for a children's game. The attached image shows boats from the same game: match their drawing style, viewing angle, size, proportions and outline exactly.

LAYOUT: wide 16:9 image with exactly 5 separate boats in one row, evenly spaced, each centered in its own invisible cell and filling about 80% of the cell's width. Every boat is perfectly horizontal, seen from above like the attached boats, with the bow pointing RIGHT and a wide, empty, plain floor. Every boat is complete, with a dark outline all the way around it. Leave a wide empty gap around every boat.

Left to right:
1. Seashell: pale pink scalloped shell hull with a cream rim
2. Lighthouse: red and white striped hull, a small glowing yellow lamp at the bow
3. Mermaid: turquoise scaly hull, pale pink rim, a purple mermaid tail at the stern
4. Kraken: purple hull with short curly tentacles along both sides, two friendly eyes at the bow
5. Royal pearl: shiny pearl-white hull, gold rim, one large pearl at the bow

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any boat. No water, wake, shadows, oars, sails, passengers, text, labels, numbers, grid lines or boxes. Only the 5 boats.
```

### `items-sheet` (done)

```text
Create one sprite sheet of game items for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 20 separate items, evenly spaced in 4 rows of 5, each centered in its own invisible cell and filling about 75% of its height. Straight-on front view. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Round gold coin with a raised rim and a simple duck footprint in the middle
2. Deep violet cut gem with a dark outline
3. Closed wooden treasure chest with gold bands and a gold lock
4. The same chest open, full of gold coins
5. Puffy golden five-pointed star

ROW 2, left to right:
1. Cream egg with orange spots
2. Shiny golden egg with darker gold spots
3. The same cream egg with a zigzag crack across the middle
4. The same golden egg with a zigzag crack across the middle
5. Beach ball with red, white, blue and yellow panels

ROW 3, left to right:
1. Whole round watermelon with dark green stripes
2. Hairy brown coconut with three dark spots
3. Round white snowball with pale blue shading
4. Shiny round black cannonball
5. Shiny round red gumball

ROW 4, left to right:
1. Shiny round blue gumball
2. Shiny round yellow gumball
3. Large sugary red gumdrop
4. Tree stump with rings on top and a little moss
5. Jagged chunk of pale blue ice

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any item. No ground, water, glow, sparkles, shadows on the ground, text, labels, numbers, grid lines, boxes, characters or faces. Only the 20 items.
```

### `duckhats-sheet` (done)

```text
Create one sprite sheet of tiny costumes for a cartoon duck. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character, a duck or any head.

LAYOUT: wide 16:9 image with exactly 20 separate items, evenly spaced in 4 rows of 5, each centered in its own invisible cell and filling about 75% of its height. Every item is drawn as worn by an invisible round-headed duck that faces RIGHT: a side view turned slightly toward the viewer, with the front of the item on the right. All are sized for the same head. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Cool black sunglasses with solid dark lenses and one side arm reaching left
2. Round red-framed glasses with solid pale blue lenses and one side arm reaching left
3. Big red hair bow with white dots
4. Puffy white chef's hat
5. Cozy red knitted scarf wrapped in a ring, with one end hanging down

ROW 2, left to right:
1. Single large white and yellow daisy
2. Blue headphones: a band with one big round ear cup in the middle
3. Black pirate hat with gold trim and a small friendly skull
4. Royal blue wizard hat with gold stars, tip bent to the left
5. White astronaut helmet with an empty round opening on the right side

ROW 3, left to right:
1. Black ninja headband with two loose ends flying to the left
2. Gold crown with red and blue jewels
3. Blue striped nightcap drooping to the left, with a white pompom
4. Red and white sweatband
5. Blue swim cap with swim goggles resting on the front

ROW 4, left to right:
1. Black top hat with a red band
2. Red and yellow striped cone party hat with a blue pompom
3. Top half of a cracked white eggshell, worn like a hat, with a zigzag lower edge
4. Gray granny hair bun with small round gold glasses in front of it
5. Large golden four-pointed sparkle

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any item. No heads, ducks, faces, shadows on the ground, text, labels, numbers, grid lines or boxes. Only the 20 items.
```

### `glasses-sheet` (done)

```text
Create one sprite sheet of funny glasses and face accessories for a children's game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character or any face.

LAYOUT: wide 16:9 image with exactly 10 separate items, evenly spaced in 2 rows of 5, each centered in its own invisible cell and filling about 80% of the cell's width. Perfectly straight front view, level, not tilted, no side arms visible. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item.

ROW 1, left to right:
1. Cool black sunglasses with solid glossy black lenses
2. Red heart-shaped glasses with solid red lenses
3. Gold star-shaped glasses with solid yellow lenses
4. Blue swim goggles with solid light blue lenses and a short strap on each side
5. Big round black nerdy glasses; the two lens openings are empty and show the background

ROW 2, left to right:
1. Black eye patch on the LEFT side, with a thin black strap running diagonally up to the right
2. Gold monocle with a short hanging gold chain; the lens opening is empty and shows the background
3. White cardboard 3D glasses with one solid red lens on the left and one solid blue lens on the right
4. Big curly brown mustache
5. Shiny round red clown nose

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple on any item. No heads, eyes, faces, shadows, text, labels, numbers, grid lines or boxes. Only the 10 items.
```

### `pirate-sheet` (done)

```text
Create one sprite sheet for a funny pirate battle in a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character from the attached image.

LAYOUT: wide 16:9 image with exactly 8 separate drawings in 2 rows. The top row is tall, about 60% of the image height, and holds 3 ships. The bottom row holds 5 seagulls. Everything is evenly spaced and centered in its own invisible cell. Every drawing is complete, with a dark outline all the way around it. Leave a wide empty gap around every drawing, so nothing touches a neighbor or the image edge.

TOP ROW: the same chubby wooden toy pirate ship three times, same size and position, seen from the side, sailing LEFT. Pointed bow with a small triangular sail on the left, raised cabin deck with two glowing windows on the right, one tall mast in the middle with a big cream sail showing a dark fish skeleton, a small black flag on top, a red stripe and gold trim along the hull, and three round cannon ports in the hull. The decks are empty. The bottom of the hull is flat and complete.
1. Perfect condition
2. Damaged: a tan patch sewn on the sail, a few cracked planks
3. Badly damaged but funny: the mast is shorter and snapped at the top, the sail is torn, planks are missing, bandages on the hull

BOTTOM ROW: chubby white seagulls with gray wings and an orange beak, standing, full body, all facing LEFT, all the same size:
1. Captain seagull with a black pirate hat with gold trim and an eye patch, standing proudly
2. The same captain shouting with a wide open beak, one wing pointing left
3. The same captain shocked, feathers ruffled, hat flying up
4. The same captain dizzy, with swirly eyes and a crooked hat
5. Crew seagull with a red bandana, looking through a brass telescope

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta, pink or purple. No water, waves, smoke, fire, shadows on the ground, text, labels, numbers, grid lines or boxes. Only the 8 drawings.
```

## Bonus games, seashell and harbor extras (attach `hippo-sheet` as the style guide)

### `barnacle-sheet` (done)

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 7 separate items in 2 rows. Straight-on side view. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

TOP ROW (upper 60% of the image), one large item, centered:
1. Toy tugboat seen exactly from the side, bow on the left, about 2.3 times as wide as it is tall. The hull is the lower two thirds: a long, deep, smooth, completely blank hull with a flat bottom, plain white with pale gray shading, and one thick light gray stripe along its top edge. On the hull's middle sits a small white cabin with a flat light gray roof, one large round window in the center and one small square window on each side, all with plain pale blue glass. The whole boat is only white, gray and pale blue, because the game colors it later. No name, anchor, flag or people.

BOTTOM ROW (lower 30% of the image), 6 items, evenly spaced, left to right:
1. One small cream cone-shaped barnacle with ridges and a dark opening on top
2. A cluster of three of the same barnacles
3. King Barnacle: a big round cream barnacle with a grumpy funny face, thick eyebrows and a small gold crown
4. The same King Barnacle, same size, squeezing its eyes shut, with cracks in its shell and its crown tilted
5. A hanging clump of wavy green seaweed, attached at the top
6. A sturdy brown wooden stand for holding up a boat, wider at the bottom

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any item. No ground, water, shadows on the ground, text, labels, numbers, grid lines or boxes. Only the 7 items.
```

### `bonus-sheet` (done)

```text
Create one sprite sheet of game items for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 10 separate items, evenly spaced in 2 rows of 5, each centered in its own invisible cell and filling about 75% of its height. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Red and white life ring seen straight on, a perfect circle, with the flat background color showing through its hole
2. The same life ring lying flat, seen from a low angle as a wide oval, with the flat background color showing through its hole
3. Round green lily pad with one notch, seen from above
4. The same lily pad with a white water lily flower on it
5. Small tan sticking plaster, tilted

ROW 2, left to right:
1. Back of a playing card: upright rectangle with rounded corners, exactly 4 wide by 5 tall, icy blue with a pale frosty border and one large white snowflake in the middle
2. Front of the same card, exactly the same size and shape: completely blank creamy white middle with the same pale frosty border
3. Front of the same card with a shiny gold border and a blank creamy white middle
4. Glossy red heart
5. One simple chunky white and pale blue snowflake

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any item. No ground, water, glow, sparkles, shadows on the ground, text, labels, numbers, grid lines, characters or faces. Only the 10 items.
```

### `balloons-sheet` (done)

```text
Create one sprite sheet of party items for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 10 separate items, evenly spaced in 2 rows of 5, each centered in its own invisible cell and filling about 80% of its height. Straight-on front view. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

ROW 1, left to right, five round party balloons, exactly the same shape and size, each with a small knot and no string:
1. Red
2. Orange
3. Blue
4. Purple
5. Pink

ROW 2, left to right:
1. The same balloon in shiny gold with a white star on it
2. The same balloon, see-through pale lilac, with a violet gem inside it
3. A bigger, rounder balloon with red and white stripes and a large yellow star in the middle, and a small knot
4. Cartoon pop: a white and yellow starburst with a few torn scraps of red balloon
5. Upright candy cane pipe: a short, wide, straight red and white striped tube with a thick gold rim at the top

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any item. No ground, strings, glow, shadows on the ground, text, labels, numbers, grid lines, boxes, characters or faces. Only the 10 items.
```

### `trail-sheet` (done)

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 12 separate items, evenly spaced in 3 rows of 4, each centered in its own invisible cell and filling about 75% of its height. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Peach and cream scallop seashell, fan side up
2. Small orange fish, side view, facing RIGHT
3. Small yellow fish with blue stripes, side view, facing RIGHT
4. Small purple fish, side view, facing RIGHT

ROW 2, left to right:
1. Pale blue glass bottle with a cork and a rolled paper message inside, tilted
2. Blue gift box with a yellow ribbon and bow
3. The same gift box hanging from a small red and white parachute
4. Pale tan sandy islet seen from slightly above, a wide flat oval, empty

ROW 3, left to right:
1. Friendly white seagull with gray wings flying, side view, facing RIGHT, wings raised high, feet tucked in
2. The same seagull, same size, facing RIGHT, wings pushed down
3. Shiny blue toy cannon barrel with yellow bands and a white star, side view, perfectly horizontal, opening on the RIGHT, no wheels or cart
4. Low brown wooden cannon cart with two spoked wheels, side view, with no cannon on it

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any item. No water, splashes, glow, shadows on the ground, text, labels, numbers, grid lines or boxes. Only the 12 items.
```

### `barnacle-bg` (done)

```text
Create a wide 16:9 background scene for a children's game. The attached image is a character sheet from the same game: match its cel-shaded, rounded, toy-like style, but use softer colors and thin, gentle outlines, so game characters stand out in front. Do not draw the character.

SCENE: a sunny beach seen straight on. The top half is light blue sky with a few puffy clouds and a smiling-free plain yellow sun near the top right. A narrow band of turquoise sea crosses the whole image from 54% to 60% of the way down. Everything below is smooth golden sand. One red and white beach umbrella stands on the sand near the right side, and a small bucket and spade near the lower right.

Keep the middle of the image and the lower left empty and calm, because a boat and a duck go there. Keep all objects away from the outer 8% on the left and right, which may be cropped. The scene fills the whole image. No boats, animals, people, text or border.
```

### `rescue-bg` (done)

```text
Create a wide 16:9 background scene for a children's game. The attached image is a character sheet from the same game: match its cel-shaded, rounded, toy-like style, but use softer colors and thin, gentle outlines, so game characters stand out in front. Do not draw the character.

SCENE: a friendly swamp pond seen from high above. Calm teal-green water with a few soft pale ripples fills almost the whole image. Along the top edge only, down to 12% of the way, runs a brown muddy bank with green reeds, cattails and a few round mossy stones.

Keep all the water open and empty: no lily pads, logs or plants in it. The outer 8% on the left and right may be cropped. The scene fills the whole image. No boats, animals, people, text or border.
```

### `balloons-bg` (done)

```text
Create a wide 16:9 background scene for a children's game. The attached image is a character sheet from the same game: match its cel-shaded, rounded, toy-like style, but use softer colors and thin, gentle outlines, so game characters stand out in front. Do not draw the character.

SCENE: a dreamy candy land seen straight on. A pale pink sky fades to creamy white lower down, with a few fluffy cotton candy clouds. Along the bottom, below 82% of the way down, are low rolling pink frosting hills with a few small lollipops and gumdrops near the far left and far right.

Keep the sky very pale, open and empty, because colorful balloons float there. The outer 8% on the left and right may be cropped. The scene fills the whole image. No balloons, animals, people, text or border.
```

### `match-bg` (done)

```text
Create a wide 16:9 background scene for a children's game. The attached image is a character sheet from the same game: match its cel-shaded, rounded, toy-like style, but use softer colors and thin, gentle outlines, so game characters stand out in front. Do not draw the character.

SCENE: a cozy snowy day seen straight on. A pale icy blue sky fades to almost white, with soft distant snowy mountains. A few small snow-covered pine trees stand near the far left and far right. Smooth white snow covers the bottom, below 90% of the way down.

Keep the whole middle very pale, plain and empty, because playing cards go there. Keep the lower right snow empty too. The outer 8% on the left and right may be cropped. The scene fills the whole image. No falling snow, animals, people, text or border.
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

## Next up (written 2026-12-28)

Everything here is one picture per prompt. Save each in `C:\quack` under its heading name. The first five were given in chat on 12-25 and are repeated so they live in one place.

### `icons-sheet` (powers and buttons, magenta background)
```text
Create one sprite sheet of game icons for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 20 separate icons, evenly spaced in 4 rows of 5, each centered in its own invisible cell and filling about 75% of its height. These icons are shown very small, so make every shape big, chunky and simple, with few details. Every icon is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every icon, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Yellow lightning bolt
2. Chunky blue arrow curving up and over, like a big hop
3. Chunky light blue swirl arrow, spinning in a circle
4. Shiny pale blue bubble
5. Gold bugle horn

ROW 2, left to right:
1. Red horseshoe magnet with silver tips
2. Pale yellow crescent moon
3. Four chunky green arrows pointing outward to the four corners
4. Big curling blue ocean wave with white foam
5. Blue shield with a gold rim

ROW 3, left to right:
1. Small wooden boat bench with a red cushion
2. Two tiny yellow ducklings side by side
3. Brown wooden toy duck on a small stand
4. Chunky green plus sign
5. Shiny golden feather

ROW 4, left to right:
1. Silver wrench, tilted
2. Blue toy camera with a big round lens
3. Gold padlock, closed
4. Small arched wooden bridge, side view
5. Orange warning triangle with rounded corners and a white exclamation mark

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any icon. No buttons, circles or frames behind the icons, no glow, sparkles, ground shadows, text, labels, numbers, grid lines or boxes. Only the 20 icons.
```

### `iconstwo-sheet` (shop and menus, green background)
```text
Create one sprite sheet of game icons for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 18 separate icons, evenly spaced in 3 rows of 6, each centered in its own invisible cell and filling about 70% of its height. These icons are shown very small, so make every shape big, chunky and simple, with few details. Every icon is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every icon, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Pink piggy bank with a gold coin above its slot
2. Party popper bursting with red, yellow, blue and pink confetti
3. Red, yellow, blue and purple beam of light shining straight down, wider at the bottom
4. Round prize wheel with red, yellow, blue and purple slices and a small pointer on top
5. Ring made of chunky purple and yellow stars
6. Purple music note

ROW 2, left to right:
1. Shiny pink disco ball
2. Round yellow star sticker with one corner peeling up
3. Wooden paint palette with red, yellow, blue and purple paint
4. Paintbrush with a red paint tip, tilted
5. Closed blue book with a gold anchor on the cover
6. Fancy empty gold picture frame, with the flat background color showing through the middle

ROW 3, left to right:
1. Blue loudspeaker with two white sound waves
2. White play triangle with rounded corners, pointing right
3. Two thick white upright pause bars with rounded corners
4. Blue round badge with a gold rim and a white star
5. White cartoon glove, pointing straight up with one finger
6. Smiling-free plain yellow sun with chunky short rays

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any icon. No buttons, circles or frames behind the icons, no glow, ground shadows, text, labels, numbers, grid lines or boxes. Only the 18 icons.
```

### `flags-sheet` (flags, "Help!" bubbles and whirlpools)
```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 12 separate items, evenly spaced in 3 rows of 4, each centered in its own invisible cell. Every item is complete, with a thick dark outline all the way around it. Leave a wide empty gap around every item, so nothing touches a neighbor or the image edge.

The 7 flags are cloth only, with no pole or rope. Each is completely flat and straight, with no waves or folds, because the game makes them flutter. The six rectangular flags are exactly the same size, 3 wide by 2 tall.

ROW 1, left to right:
1. Red triangle pennant, wide side on the LEFT, point on the RIGHT
2. Blue flag with one big white star
3. White flag with one big red heart
4. Flag with six horizontal rainbow stripes

ROW 2, left to right:
1. Yellow flag with a simple white duck shape with an orange bill
2. Black flag with a friendly smiling white skull
3. Black and white checkered racing flag
4. Wide empty white speech bubble with a small tail at the bottom center

ROW 3, left to right:
1. Small round empty white speech bubble with a small tail at the bottom left
2. Empty white shout bubble with a spiky edge and a small tail at the bottom center
3. Blue whirlpool seen from directly above, a perfect circle with three white foam arms spiraling into a dark blue center
4. The same whirlpool, same size, made of melted brown chocolate with cream swirls

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any item. No water, glow, shadows on the ground, text, letters, labels, numbers, grid lines or boxes. Only the 12 items.
```

### `bridges-sheet`
```text
Create one sprite sheet of footbridges for a children's boat game. The attached image is a character sheet from the same game: match only its drawing style (thick even dark outline, smooth cel shading, rounded toy-like shapes, bright colors). Do not draw the character.

LAYOUT: wide 16:9 image with exactly 4 separate bridges, one per row, stacked from top to bottom with a wide empty gap between them. Every bridge is perfectly straight and horizontal, seen from almost directly above, exactly the same size, about 9 times as wide as it is tall, and centered with empty space at both ends. Each has a flat walkway of evenly spaced boards, and a low rail along the top edge and the bottom edge with evenly spaced posts. The pattern is identical all along its length, because the game makes bridges longer or shorter. No arch, slope or curve. Every bridge is complete, with a thick dark outline all the way around it.

Top to bottom:
1. Harbor bridge: warm light brown wooden boards, brown posts, cream rope rails
2. Swamp bridge: old dark brown boards with a little green moss, twisty green vine rails
3. Candy bridge: cream wafer boards, red and white candy cane rails, round red candy posts
4. Snow bridge: pale blue ice boards, white snowy rails, round snowball posts

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta or pink on any bridge. No water, land, shadows on the ground, characters, text, labels, numbers, grid lines or boxes. Only the 4 bridges.
```

### `app-icon` (square; attach `duck-sheet`)
```text
Create a square 1:1 app icon for a children's boat game. The attached image shows the game's duck: draw this exact same duck, with the same colors, face and drawing style.

SCENE: the happy yellow duck wears a navy blue captain's cap with a gold anchor and sits in a small shiny red toy boat, facing slightly right and smiling. Around it is bright turquoise water with one white ripple ring and two small white sparkles. The water fills the whole square, edge to edge.

Make the duck big and bold, so it is easy to recognize when the icon is very small. Keep the duck, cap and boat inside the middle 70% of the picture, because phones cut the corners off. No text, letters, border, frame or rounded corners.
```

### `dressed-sheet` (costumes already on; attach `duck-sheet`)

Replaces the hats that are pasted on in code, so nothing can slip out of place again.

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet of the game's yellow duckling: every duck on the new sheet is this exact same duckling, with the same face, body, colors, size and drawing style. Only the costume and the attitude change.

LAYOUT: wide 16:9 image with exactly 20 separate ducks, evenly spaced in 4 rows of 5, each centered in its own invisible cell and filling about 75% of its height. All ducks are the same size and face RIGHT. Each COLUMN is one character, wearing the same complete costume in all 4 rows. Costumes fit snugly on the head and body, and never float or cover the eyes unless the text says so. Every duck is complete, with a thick dark outline. Leave a wide empty gap around every duck, so nothing touches a neighbor or the image edge.

COLUMNS, left to right:
1. SLEEPY: long droopy blue nightcap with a white pom-pom, heavy half-closed eyes, always about to nod off
2. ZOOMY: red sweatband, leaning forward, wide excited eyes, can't stand still
3. COOL: black sunglasses that cover the eyes, one eyebrow up, relaxed smirk, wings tucked back
4. FANCY: small black top hat with a red ribbon and a little red bow tie, chin up, very polite
5. PARTY: striped cone party hat with a pom-pom, beak wide open, wings up

ROW 1: walking, one foot forward, showing off the character's own style of walk.
ROW 2: waiting on a dock and getting impatient, in the character's own way.
ROW 3: floating in the water, seen from the waterline up, calling for help, in the character's own way. Cut the body off in a clean flat line at the waterline. Do not draw any water.
ROW 4: rescued and delighted, cheering in the character's own way.

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any duck. No water, dock, shadows on the ground, glow, confetti, text, labels, numbers, grid lines or boxes. Only the 20 ducks.
```

### `dressedtwo-sheet` (attach `duck-sheet`)

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet of the game's yellow duckling: every duck on the new sheet is this exact same duckling, with the same face, body, colors, size and drawing style. Only the costume and the attitude change.

LAYOUT: wide 16:9 image with exactly 20 separate ducks, evenly spaced in 4 rows of 5, each centered in its own invisible cell and filling about 75% of its height. All ducks are the same size and face RIGHT. Each COLUMN is one character, wearing the same complete costume in all 4 rows. Costumes fit snugly on the head and body, and never float or cover the eyes unless the text says so. Every duck is complete, with a thick dark outline. Leave a wide empty gap around every duck, so nothing touches a neighbor or the image edge.

COLUMNS, left to right:
1. BABY: half a cracked white eggshell on its head, extra round, huge shiny eyes
2. GRANNY: small round glasses, lilac shawl and a tiny grey bun, kind and slightly cross
3. SPORTY: blue swim cap and swim goggles pushed up on the forehead, chest out
4. MUSIC: big purple headphones, eyes closed with joy, mid-dance
5. NINJA: black headband tied behind the head with two short tails, serious focused eyes. The headband goes around the forehead, never around the neck

ROW 1: walking, one foot forward, showing off the character's own style of walk.
ROW 2: waiting on a dock and getting impatient, in the character's own way.
ROW 3: floating in the water, seen from the waterline up, calling for help, in the character's own way. Cut the body off in a clean flat line at the waterline. Do not draw any water.
ROW 4: rescued and delighted, cheering in the character's own way.

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any duck. No water, dock, shadows on the ground, glow, music notes, text, labels, numbers, grid lines or boxes. Only the 20 ducks.
```

### `brainy-sheet` (the tips duck; attach `duck-sheet`)

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet of the game's yellow duckling. Draw one new character in the same style: BRAINY, the clever duck who explains things. Brainy is a slightly taller, slightly older version of the same yellow duck, with big round red glasses, a navy blue graduation cap with a gold tassel, and a small navy blue bow tie. Brainy is warm, a little clumsy and very sure of every answer.

LAYOUT: wide 16:9 image with exactly 8 separate poses, evenly spaced in 2 rows of 4, each centered in its own invisible cell and filling about 80% of its height. Brainy has the same size, costume and colors every time. Every pose is complete, with a thick dark outline. Leave a wide empty gap around every pose, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Waving hello with one wing, big smile
2. Pointing to the RIGHT with one wing, beak open, explaining
3. Pointing straight UP with one wing, proud: "one important thing!"
4. Thinking, wing on chin, looking up

ROW 2, left to right:
1. Reading a big blue book, glasses sliding down
2. Alarmed, wings on cheeks, cap jumping off the head: "watch out!"
3. Cheering, both wings up, eyes closed with joy
4. Oops: cap over one eye, glasses crooked, embarrassed smile

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on the character. No shadows on the ground, glow, text, letters, labels, numbers, grid lines or boxes. Only the 8 poses.
```

### `splats-sheet` (silly things hitting your screen; attach `hippo-sheet`)

```text
Create one sprite sheet of funny "squashed against the window" pictures for a children's boat game. The attached image is a character sheet from the same game: match its drawing style (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors), and use this exact hippo for picture 1.

Each character has just bumped into a pane of glass between them and the viewer, and is pressed flat against it: seen from the front, face and belly flattened and spread wide, cheeks squished, both arms or flippers spread out flat, eyes looking in two different directions, tongue out. It is silly and harmless, like a cartoon. Nobody is hurt.

LAYOUT: wide 16:9 image with exactly 8 separate pictures, evenly spaced in 2 rows of 4, each centered in its own invisible cell and filling about 85% of its height. THE WHOLE BODY SHOWS in pictures 1 to 6: head, round belly, arms or flippers, and both feet or the tail at the bottom, with a closed rounded outline all the way around. Never crop a character or end it in a straight line.

Every picture is complete, with a thick dark outline. Leave a wide empty gap around every picture, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. The purple hippo
2. A green alligator with a cream belly and a smug grin gone wrong
3. A round pink jellyfish with its tentacles spread like a star
4. A grey seal with its nose squashed sideways

ROW 2, left to right:
1. A white seagull pirate captain with an eye patch, feathers everywhere, black captain's hat bent flat
2. A red tin wind-up toy duck with a key, squashed, one spring popping out
3. A big round light blue water splat with drips running down
4. A big dark purple ink splat with drips running down

BACKGROUND: one perfectly flat solid pure magenta #FF00FF, edge to edge. Never use magenta on any picture. No glass, cracks, frames, glow, text, labels, numbers, grid lines or boxes. Only the 8 pictures.
```

### `escape-sheet` (the pirates' getaway; attach `pirate-sheet`)

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet from the same game with a seagull pirate captain, his crew and their ship: use these exact same seagulls, with the same costumes, colors and drawing style.

The pirates' ship has just sunk, and they are fleeing in a tiny, overloaded wooden rowboat. Side view, the boat's front pointing LEFT.

LAYOUT: wide 16:9 image with exactly 6 separate pictures, evenly spaced in 2 rows of 3, each centered in its own invisible cell and filling about 80% of its width. The rowboat has the same size and colors every time. Cut the bottom of the boat off in a clean flat line at the waterline. Every picture is complete, with a thick dark outline. Leave a wide empty gap around every picture, so nothing touches a neighbor or the image edge.

ROW 1, left to right:
1. Rowing in panic: the captain points ahead and shouts, two crew gulls pull the oars forward
2. The same scene, oars pulled back, everyone leaning the other way
3. The boat leaks: a small fountain of water in the middle, one gull bails with a teacup

ROW 2, left to right:
1. Everyone realizes they are going the wrong way: all heads turned back, captain's wing on his forehead
2. A small yellow duckling in a cannonball helmet stands proudly on the captain's hat and points the way, the captain looks up, furious
3. The captain shakes his fist at the viewer while the crew wave goodbye politely

BACKGROUND: one perfectly flat solid pure green #00FF00, edge to edge. Never use green on any picture. No water, waves, shadows, speech bubbles, text, labels, numbers, grid lines or boxes. Only the 6 pictures.
```

### `title-bg` (a painted first screen; attach `harbor-sheet`)

```text
Create a tall 9:16 title picture for a children's boat game. The attached image is a sheet from the same game: match its houses, trees and drawing style exactly, in a calm storybook way, with soft morning light, gentle colors and a few carefully placed details. It should feel like the cover of a good picture book, not like an advertisement.

SCENE, top to bottom: a wide, open, pale morning sky with two soft clouds (top 30%, kept empty for the title). Low green hills far away. At 35% from the top, the horizon, with one small harbor island on the LEFT: a sandy edge, a blue-roofed house, a green-roofed house, a palm tree and a short wooden dock. Below it, calm turquoise water that slowly gets deeper in color, with a few thin white wave lines. The bottom 55% is only quiet water, because the game puts its buttons there.

No boats, animals, people, text, letters, logo, border or frame.
```

### `leaps-sheet` (whole bodies for jumping; attach `hippo-sheet`)

All the creature pictures so far stop at the shoulders, because they were drawn sitting in water. The game now hides that edge in curved water and foam. These pictures would let us show the whole body when somebody jumps right out.

```text
Create one sprite sheet for a children's boat game. The attached image is a character sheet from the same game: match its drawing style exactly (thick even dark outline, smooth cel shading, one soft shadow, glossy highlight from the upper left, rounded toy-like shapes, bright colors), and use this exact hippo for the first column.

LAYOUT: wide 16:9 image with exactly 12 separate pictures, evenly spaced in 2 rows of 6, each centered in its own invisible cell and filling about 80% of its height. Each COLUMN is one character. All face the viewer, have the same head size, and wear no hat or crown. Every picture is complete, with a thick dark outline. Leave a wide empty gap around every picture, so nothing touches a neighbor or the image edge.

THE WHOLE BODY SHOWS in every picture: head, round belly, arms or flippers, and both feet or the tail at the bottom, with a closed rounded outline all the way around. Never crop a character or end it in a straight line.

COLUMNS, left to right:
1. The purple hippo, chubby, short legs with round toes
2. A green alligator with a cream belly, short legs and a thick tail
3. A round pink-red jellyfish with short wavy tentacles that all end in rounded tips
4. A grey seal with a pale belly, two front flippers and a tail fin
5. A brown walrus with two white tusks, a big belly, flippers and a tail fin
6. A pink octopus with exactly eight short curly arms

ROW 1: leaping straight up, arms spread wide, mouth open in a silly roar, belly forward, feet dangling.
ROW 2: belly flop, falling toward the viewer, arms and legs spread out like a star, cheeks puffed, eyes squeezed shut.

BACKGROUND: one perfectly flat solid pure blue #0000FF, edge to edge. Never use pure blue on any character. No water, splashes, ground shadows, glow, text, labels, numbers, grid lines or boxes. Only the 12 pictures.
```
