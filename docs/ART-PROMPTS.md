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

### `prank-walk.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a mischievous wind-up toy duck, tomato red with a stitched seam, a golden wind-up key on its back, small black wheels instead of feet, a round pink painted cheek, side view facing RIGHT, bare head with no hat. Pose: rolling along on its wheels with a sly sideways grin. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
```

### `prank-swim.png`

```text
Children's mobile game sprite, polished 2D cartoon vector look: thick, even, darker-tone outline (never black), smooth cel shading with one soft shadow and one glossy highlight from the upper left, big friendly eyes, rounded toy-like shapes, bright saturated colors. Must read clearly at 60 pixels wide. Subject: a mischievous wind-up toy duck, tomato red with a stitched seam, a golden wind-up key on its back, small black wheels instead of feet, a round pink painted cheek, side view facing RIGHT, bare head with no hat. Pose: floating like a bath toy, wheels hidden, sly grin. One single character, whole pose visible, centered, filling about 85% of a square 1:1 image. Background: perfectly flat solid pure green #00FF00, edge to edge, no gradient. No ground shadow, no water, no scenery, no text, no border, no extra objects. Do not use the background color on the character.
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
