# Quack Harbor polish plan

## Fixed (in the working copy, not committed)

| Problem | Effect |
|---|---|
| Two functions named `drawGull` | Since v1.8, Captain Squawk and his mate were missing from the pirate ship |
| Rainbow Wave did not load the Duck Cannon | The pirate fight could become impossible to win |
| Prank Duck could explode after a win | Took a star away |
| Names put into the page unescaped | A name like `<3 Mia` broke setup; a co-op friend's name could inject markup |

Added: the Art Studio removes flat green or magenta backdrops and trims uploads.

## Art review

- Good already: consistent colors, readable characters, clear silhouettes.
- Hippo and Gator bosses are the same drawing as the small creatures, plus a crown. This is the biggest gap.
- Creatures are floating heads. The seal is the plainest and the gator reads thin.
- Characters have outlines; houses and islands do not, so they look like two styles.

## Three similar games, and what to borrow

| Game | What it does | For Quack Harbor | Size |
|---|---|---|---|
| Sago Mini Boats (ages 2-5) | Open-ended sailing, no rules or time pressure, surprises, a photo on arrival | **Free Sail**: no goal, no creatures, lots of fish, gulls and bottles | Medium |
| Harbor Master | Draw a route for each boat to its dock; ship types trade speed for cargo | **Draw-a-route steering**: drag a line, the boat follows it | Medium |
| Placid Plastic Duck Simulator | A calm place to be with many kinds of ducks | **Pal Pond**: every hatched pal floats together; tap for a quack | Small |

Free Sail and Pal Pond are the most fitting. Sago's arrival photo also suggests a **Captain's Album** that keeps the boss photos the game already draws.

## Recommended order

1. **Built:** Pal Pond. Open it from Duck Pals.
2. Free Sail. Best fit for Little Captain.
3. Boss art hooks, so Big Bubba and Gator King get their own pictures.
4. **Built:** Captain's Album. Open it from the Sticker Book or the trophies on the home screen.
5. Draw-a-route steering. Test with children first; it changes the core controls.

## Release note

Before publishing, bump `CACHE` in `sw.js` and the version in `index.html`, as README.txt describes.
