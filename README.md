# single-menu-fix-v54 — Ingredients version with the full v53 look

v53 (Experience Page final) + the v45 real-photo ingredients, glow and
flash — McArt only, as in v45. All 3 dishes, full v53 UI.

## What is in this build

- **Real photo ingredients orbiting McArt** (from v45): tomato wedge,
  cooked chicken drumstick, cheese wedge, fried onion ring, sliced green
  capsicum, black olives — real photos with the background cut out, each on
  two crossed cards at 90° so it stays visible flat and tilted, going
  slowly round the pizza, 14 sec per turn, radius 0.68, bobbing. To put
  the ingredients on another dish: add `orbit: true` to that dish in
  dishes.js. To turn them off for McArt: delete the `orbit: true` line.
- **Golden glow + sparkle on pop** (from v41): warm gold glow disc under
  the pizza, pulsing, thin gold ring, 8 gold sparkle stars bursting when
  the pizza pops up, plus 4 small twinkles that keep sparkling. To put it
  on another dish: add `glow: true` to that dish in dishes.js.
- **1-second light flash** when the pizza pops up.
- **Smoke** (from v40, as in v53): dark grey thin wisps, no border, behind
  a **💨 Smoke** button — OFF by default. Tap Smoke to turn it on.
- **360° button** + auto-spin (spins by itself, pauses while you touch).
- **Experience page** with the **real-time countdown**: the number is the
  real seconds left, from the phone's real data speed — big like 45 or 60
  on slow data, small like 2 or 3 on fast data. Ticks down once a second,
  jumps to the newest real estimate when a file finishes. Holds at 1 with
  "Almost there..." if the camera is still not ready. New
  **"← Back to menu"** button on the loading screen.
- **Detach works straight away**: it finishes the pop-up animation first,
  so the pizza can never vanish if Detach is tapped in the first
  1.5 seconds. "Attach back" puts the pop-up animation back.
- **Clean top bar**, label below it, no Drag: Rotate button, tidy bottom
  hint. Add to cart + Photo in AR. Self-hosted libs/.

## Not in this build

- **Crumb burst**: v45 itself lost the crumb-burst pieces when it was
  built (only the flag was left, no pieces), so there is no burst here
  either. If you want it back, it has to be rebuilt from v43, not v45.

## Upload

Upload the WHOLE folder to GitHub (a new repo, like v3), replacing
everything. Wait 2 minutes, then scan McArt in Incognito on slow mobile
data. Remember to tap the Smoke button to see the smoke with the
ingredients. The other two pizzas have no ingredients, glow or flash —
McArt only, as in v45.
