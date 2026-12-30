# Lakefront Fireworks

A fireworks show over a lake, in a browser. Shells launch from three barges and burst
over the water, which reflects them. The smoke hangs over the lake, clouds drift past
overhead and catch the light from each burst, and every burst makes its own sound, a
crack and a boom, followed by an echo off the far shore. You can switch between a **July 4th**
show at blue hour over a small lakeside town and a **New Year's Eve** show at midnight,
with a moon and a city skyline. You can also click anywhere in the sky to launch a shell there.
Now and then a salute goes off: a blinding flash and a bang you feel. And at midnight
on New Year's Eve a swarm of drones counts down to the new year.

**[See it running →](https://cmillsap.github.io/Fireworks/)**

![The July 4th show: big white, gold and pink peonies bursting at blue hour over a lakeside town with a church steeple, water tower, Ferris wheel and marina, their reflections breaking into glints on the rippling water around three launch barges](screenshot.jpg)

![The New Year's Eve show: a Saturn-ring shell, gold palms and white and green peonies over a lit city skyline at midnight, with the Ferris wheel, the bridge and the moon's path glittering across the lake](screenshot-nye.jpg)

![The midnight drone show: drones spell "2027!" in rainbow colours above the city as the midnight finale bursts below them, a star shell, ring shells and peonies, with the year reflected in the lake](screenshot-midnight.jpg)

The page generates everything you see in code when it loads. There are no model
files, no image textures and no sound files. The sky, the clouds, the hills, the
skyline, the water and every firework are built from maths, and every sound is
synthesised live with the Web Audio API. It is all one self-contained `index.html` with
three.js r170 pulled from a CDN. There is no build step and nothing to install.

---

## Running it

The easiest way is the [live version](https://cmillsap.github.io/Fireworks/).

To run it locally, **double-click `index.html`**. It loads three.js from a CDN, so
it needs an internet connection, but nothing else.

Some browsers refuse to load JavaScript modules from a `file://` URL. If you get a
blank page and a CORS or module error in the console, serve the folder over HTTP
instead:

```sh
python -m http.server 8765
# then open http://localhost:8765/index.html
```

**Requirements:** a WebGL2 browser from the last few years and a reasonable GPU. The
water, the clouds and the bloom are all per-pixel effects, so a big window on a weak
integrated GPU will struggle during a grand finale.

Browsers don't allow sound until you interact with the page, so the show starts
silent. Click anywhere, or press `Space`, `B` or `S`, to turn the audio on.

---

## Controls

| Input | What it does |
|---|---|
| **click the sky** | launch a shell that bursts where you clicked |
| **drag** | orbit the camera around the lake |
| **scroll** | zoom in and out |
| **`Space`** | launch a volley |
| **`B`** | rocket barrage (20 rockets) |
| **`S`** | fire a salute |
| **`H`** | show/hide the control panel |
| **`M`** | sound on/off |

The control panel has:

- **Display Setting:** July 4th (blue hour) or New Year's Eve (midnight). The sky,
  lighting, water, clouds and colour palettes all cross-fade between the two.
- **Number of Bursts:** how many shells each volley fires (1–20).
- **Burst Size Range:** the smallest and largest shell size, from 3" to 16". Bigger
  shells climb higher, burst wider, hang longer and are louder.
- **Launch Volley**, **Grand Finale**, **Rocket Barrage** and **Fire Salute** buttons.
- **Test Midnight:** runs the New Year's midnight drone show now (see below), starting
  5:00, 1:00 or 0:15 before midnight. Press it again to stop.
- **Auto Display:** a built-in show that fires a volley every few seconds and a
  rocket barrage every fifth time.
- **Reports** (sound on/off) and **Report Volume**.
- **Reduce Flash:** softens the sky flash from salutes to about a third, with a gentler
  rise and fall, and turns off the salute camera shake. It starts on if your system is
  set to reduce motion.

### Keyboard and screen readers

Everything in the control panel works from the keyboard, and is labelled for screen
readers, so the show can be run by ear. While a button has focus, `Space` presses that
button instead of launching a volley. Screen readers often keep single letters such as
`B` and `S` for themselves, so every shortcut has a button or switch too.

The page announces a change of setting, the start of the Grand Finale, and the New
Year's countdown: when the drones appear, at each minute, at thirty seconds and at
midnight. The last ten seconds tick, with a higher note for the final three.

---

## How it works

Every frame the page does three things:

1. **Simulate:** move every spark, rocket, smoke puff and light, and launch whatever
   the show schedule calls for.
2. **Render the reflection:** draw the whole scene from a camera mirrored below the
   water into an off-screen texture.
3. **Render the scene:** draw the scene again from the real camera. The water reads
   from that reflection texture, and the result goes through bloom and tone mapping.

The rest of this section covers each part.

### The fireworks

#### Sparks

A large shell bursts into a few hundred stars, and a grand finale can have tens of
thousands in the air at once. Creating a JavaScript object for each spark would make
the garbage collector pause the animation every few seconds. So the sparks are stored
the way a game engine would store them: as a **structure of arrays**. That's one
`Float32Array` for x positions, one for y, one for velocity, one for colour, one for
age, and so on, with room for 24,000 sparks. Adding a spark writes to the next free
slot. Removing one copies the last live spark into its slot, so the live sparks are
always one packed block at the front of the arrays. Nothing is allocated while the
show runs.

Each frame, every spark gets:

- **drag:** it slows quickly after the burst, which gives the "pop then hang" look of
  real stars;
- **gravity:** different shell types use different values (willows droop heavily,
  crossettes barely at all);
- **a light breeze:** it drifts sideways;
- **ageing:** its colour shifts from its primary to its secondary colour as it burns
  out, and strobe stars flicker on and off.

The sparks are drawn in two batches, each a single draw call:

- **Heads:** a `THREE.Points` cloud with a custom shader. Each point has a white-hot
  pinpoint centre, a saturated colour halo, and a faint cross-shaped flare like a
  camera lens produces.
- **Trails:** each spark remembers its last 10 positions. Those become 9 line segments
  that fade from bright at the head to nothing at the tail, all drawn as one big
  `LineSegments` mesh. The trails are what make a willow look like it weeps and a
  palm look like fronds.

Both use additive blending, so overlapping sparks brighten each other the way real
light does.

#### Shells

Every launch works out a **ballistic trajectory** exactly. Given the barge it fires
from, the point where it should burst, and how long the climb should take, it solves
for the launch velocity that arrives at that point at that moment, allowing for
gravity. That's how clicking the sky can put a burst right where you clicked.

When a shell reaches its apex it usually bursts as one of nine regular types:

| Type | What it does |
|---|---|
| **Chrysanthemum** | a sphere of stars with long trails, plus a bright inner pistil |
| **Peony** | a sphere of short-trailed, brightly coloured stars |
| **Willow** | long, heavy, gold or silver stars that droop and weep |
| **Ring** | a flat ring tilted at a random angle, sometimes with an inner ring or a Saturn-like core |
| **Double ring** | two rings in contrasting colours |
| **Palm** | a few thick, glowing fronds that arch over |
| **Crossette** | heavy stars that each split into four crackling sub-stars partway through |
| **Strobe** | glittering stars that flash on and off |
| **Crackle** | a chrysanthemum whose stars end in bursts of crackling "dragon eggs" |

Crossettes and crackles use a flag on each spark. When a flagged spark burns out, it
spawns its own small burst at that point (and, for crossettes, sometimes a secondary
report).

**Picture shells** draw something recognisable in the sky:

| Picture | What it looks like |
|---|---|
| **Smiley** | a ring of silver stars with two big eyes and a magenta smile |
| **Heart** | a red heart outline |
| **Star** | a gold five-pointed star outline |

A picture is laid out flat. Each shell has a 50% chance of bursting facing the viewer;
otherwise it points in a random direction, as real ones do, so it may appear edge-on or
upside down. All of its stars share the same
drag and gravity, so it keeps its shape as it opens, hangs and sinks. To look like a
real shell rather than a stamp, each one is tilted and stretched a little, its stars are
unevenly spaced, slightly off aim and burn out at different moments, and the odd one
never lights. The stars that carry the likeness, such as the eyes and the points of the
star, always do.

**Rare colours** are the ones that are hard to make with real chemistry: true blue,
purple, lavender, indigo and turquoise. They appear as peonies, chrysanthemums, rings and
double rings in that one hue, with no gold or white stars mixed in. They burn dimmer
than the regular shells, because a brighter star bleaches toward white, which is also
the trouble with real blue stars.

About 1 shell in 15 is a rare one, meaning a picture or a rare colour, in both shows.
In the Grand Finale it's 1 in 5. `RARE_CHANCE`, `FINALE_RARE_CHANCE` and
`PICTURE_FACING_CHANCE` in the code set these odds.

**Salutes** are fired for their bang. A salute bursts as a blinding white point with a
quick spit of white sparks and a ball of pale smoke, and nothing else. For an instant
the whole sky lights up cold white, brightest around the burst, and so do the clouds,
the lake, the smoke haze and the shoreline. Its report is the loudest sound in the show
(see [Sound](#sound)), and when it arrives the view takes a sharp jolt and a quick,
fading tremble, a few pixels' worth, as if the pressure wave hit the camera. About
1 shell in 50 is a salute, and 1 in 10 in the Grand Finale. `SALUTE_CHANCE` and
`FINALE_SALUTE_CHANCE` set these odds; salutes are rolled before rare shells.

The other colours come from two palettes. July 4th uses reds, whites, blues and warm golds; New
Year's Eve uses champagne gold, platinum, icy cyan and violet.

**Rocket barrages** are a separate kind of firework: about 20 sky rockets launched
almost together in a fan across all three barges. Each has a long streaming tail and
ends in a crisp white flash, usually a sharp report, and a small starburst. The
**Grand Finale** opens with a barrage, then fires three waves of shells, each bigger
than the last.

#### The midnight drone show

In the five minutes before midnight on December 31 (by your computer's clock), with
the New Year's Eve setting on, 700 drones take off from the far shore and spell out
the countdown in the sky behind the shells: `4:59` down to `0:11` in cool white, then
the last ten seconds as big gold digits that flare on each tick. At midnight they spell
the new year, `2027!`, in sweeping rainbow colours with sparkles, and stay up for a
minute before flying home and landing. If the page is opened partway through, the
drones take off then.

The regular show changes around it. During the countdown the auto show fires fewer,
smaller volleys and no barrages, and for the last 15 seconds it stops so all eyes are on
the drones. Then the **midnight finale** goes up: about half a minute of fire that
opens with salutes and a wall of shells across the sky (launched 1.5 seconds early so
they burst on the stroke of midnight), builds through sustained volleys and rocket
barrages, and ends with three walls back to back and a string of salutes. The auto
show picks up again afterwards. The finale only fires if the page is open within five
seconds after midnight; open it later and you'll see the year but not the finale.

**How the drones draw.** Each string is drawn in bold Arial into an offscreen canvas
and sampled on a hexagonal grid; each lit sample becomes a drone position. When the
text changes, every position goes to the nearest drone still free, so drones already
on a stroke of the new digit stay put and only the changed parts move. Unused drones
switch off and hover where they are. Each drone flies on a damped spring with a top
speed, dims while it's crossing the sky so the text stays readable as it changes, and
hovers with a slight wobble. The drones are ordinary scene points, so the lake
reflects them.

**Testing.** The **Test Midnight** button shifts the show's clock so it reads 5:00,
1:00 or 0:15 before the coming New Year's midnight, and switches to New Year's Eve.
Everything else runs exactly as it would on the night. The test ends itself after the
drones land, or when you stop it or switch to July 4th. `DRONE_COUNT`,
`DRONE_WINDOW_SEC`, `DRONE_HUSH_SEC` and `DRONE_CELEBRATE_SEC` in the code set the
size and timing.

#### Light from the bursts

Real fireworks light up everything around them. Here there are **six shared burst
lights**, managed like the sparks: each new burst (or mortar launch) takes whichever
light has the least brightness left. Each light is a real three.js `PointLight`, so
it lights the barges and the shoreline. Its position and colour are also passed to
the custom shaders for the water, the clouds and the smoke haze, so the whole scene
flashes in the colour of each burst and fades with it.

### The sky and clouds

The **sky** is a large inverted sphere with a shader that paints a gradient between the
horizon and the zenith. The July 4th sky is a deep blue-hour gradient with an
afterglow still lingering low in the west. The New Year's Eve sky is a midnight
gradient with a faint warm glow over the city. Switching modes doesn't swap scenes: a
single `modeMix` value goes smoothly from 0 to 1, and every shader blends between the
two looks with it. The moon is drawn in the same shader: a crisp disc of the correct
apparent size with some shading for the maria, surrounded by a soft halo.

The **stars** are 1,600 points scattered on a dome, each with its own colour
(blue-white, white or warm) and its own twinkle rate. On July 4th only the brightest
stars high in the sky have come out yet.

The **clouds** are drawn on a second dome just inside the stars, so they can pass in
front of the stars and the moon. They are *shaded* as a flat layer of cloud 170 m up:
for each pixel, the shader finds where the view ray hits that layer. That gives correct
perspective, with clouds bunching up and shrinking toward the horizon. It also means
each burst lights the actual patch of cloud above it. The cloud shapes are fractal
noise, distorted by more noise so the edges look organic. They drift at about
5 m/s in the same direction as the breeze on the lake. Their lighting comes from four
sources:

- **Sunset afterglow (July 4th):** the sun is just below the western horizon, so the
  cloud undersides facing it glow pink and orange, and thin edges glow most. The shader
  takes one sample of the cloud shape a little way toward the light to tell thick
  cores from thin edges, so thick cores stay in shadow.
- **Moonlight (New Year's Eve):** a forward-scattering phase function (Henyey–Greenstein)
  gives the thin edges of clouds near the moon a bright silver lining.
- **City glow:** the undersides above the far shore pick up a warm orange glow from the
  lights below.
- **The fireworks:** each burst light lights the cloud base above it.

### The far shore

Everything on the far shore stands on an arc about 180 m away. The buildings are not
separate objects: each mode's buildings are merged into one mesh, so the whole city is
a single draw call. Every vertex carries its facade coordinates (which column and
storey it is on) and a few numbers about its building: window style, how many windows
are lit, and how hazy it is.

- **Windows** are drawn by the building shader, not modelled. The facade is a grid of
  cells, and a hash of each cell decides whether it is lit. Offices light whole floors
  in cool white, so lit floors read as bands; homes have scattered warm windows and the
  odd flickering blue TV; shops have one wide, bright ground-floor window. About one
  window in sixteen switches on or off every 20–80 seconds. The material is still a
  standard lit material, so a burst also lights the facades.
- **The New Year's Eve city** has three rows. Low waterfront blocks sit in front,
  downtown towers in the middle and a hazier, bluer row behind climbs the hillside.
  Four landmark towers rise out of it: a supertall tower with setbacks, a colour-cycling
  glass crown and a spire; a stepped art-deco tower with a gold crown; a slender tower
  with an antenna; and a broad office slab. Roofs carry water tanks, plant rooms and
  radio masts, and red obstruction lights pulse on the tallest tops. A suspension bridge
  with lit cables crosses a river mouth, and a train crosses it every 38 seconds.
- **The July 4th town** has storefronts along the water, gabled houses up the slope, a
  floodlit church steeple and a water tower.
- **In both modes** there's a Ferris wheel at the fair, a marina of masts with anchor
  lights, headlights and tail lights moving along the shore road, aircraft crossing
  far off with blinking wingtips and strobes, and the crowd's camera flashes along the
  shore. Each burst adds to the crowd's excitement, so a grand finale sets off a
  flurry of flashes.

The layout uses a seeded random generator, so the skyline is the same on every visit.

### The water

The lake is the most involved part of the page. It's a single plane with a custom
shader, and most of what it does comes from studying how real water looks at night.

**Reflection.** Before the main render, the scene is drawn from a camera mirrored below
the water surface into a half-resolution HDR texture. The water samples that texture
at its own position on screen, so everything above the water appears mirrored in it:
fireworks, sky, clouds, moon, barges and city lights.

**Waves.** The surface height is never stored anywhere. Instead, the shader works out
the surface slope (the normal) for every pixel from formulas:

- **Long swells:** three gentle waves that also move the vertices, and match the bobbing
  of the barges.
- **Wind waves:** 12 more waves with wavelengths from 11 m down to about half a metre.
  Each one:
  - travels in a direction scattered around the wind direction;
  - moves at the speed real deep-water waves of that size do (ω = √(gk)), so long waves
    outrun short ones;
  - has an `exp(sin)` profile, which gives sharp crests and broad, flat troughs;
  - exists only in drifting patches. Without that, the overlapping crests line up into
    an obvious diamond grid.
- **Bent wavefronts:** slow noise shifts where every wave sits, so crests curve instead
  of running in straight lines.

**Wind patches.** A real lake isn't uniformly rough. There are smooth, glassy areas
next to ruffled ones where a gust is passing, often called cat's paws. A slow,
drifting noise field gives each spot on the lake a local wind strength. Short chop
almost disappears where it's calm and grows strong in gusts. A second, stretched
noise adds **windrows**: long, narrow streaks running with the wind, alternating
smooth and rough.

**Streaks of light.** On rippled water a point of light doesn't reflect as a point. It
becomes a long vertical column broken into glints. That's the most recognisable thing
about fireworks over water, and the water shader reproduces it in three steps:

1. It shifts the reflection about six times more vertically than sideways.
2. It blurs the reflection vertically, over a distance that grows with how rough the
   water is.
3. It breaks the brightest parts into glints where the wave crests are, using a
   crest-height value the wave calculation produces along the way.

**Distant water.** Ripples far away are smaller than a pixel. If the shader kept them,
they would alias into shimmer. If it just dropped them, distant water would turn into
a perfect mirror, which real water never is. Instead:

- the shader measures how much lake one pixel covers (with `fwidth`);
- it fades out each wave that's too small to see at that size;
- it turns the missing ripples into **extra blur** in the reflection.

So distant water looks glossy and smeared, as it does in real life.

**Fresnel.** How much water reflects depends on the viewing angle. It's about 2% when
you look straight down and close to 100% when you look across it. The shader uses
water's real value for that (Schlick's approximation with F0 = 0.02), so the water near
the camera is dark and you see into it, while the far water turns into a mirror. That
gradient is a big part of why it reads as water rather than a shiny floor.

**Things touching the water.**

- **Barges:** a broken, churning line of foam hugs each hull, and small ripple rings
  spread from it, stronger when the barge is bobbing fastest. The foam is lit by the
  moon and by the bursts.
- **Mortar launches:** each shot sends a ripple ring out across the lake, and bigger
  shells make wider, slower rings.
- **Embers:** a spark that hits the water while still burning makes a tiny ripple, a
  dot of froth and a last little flash.

All of the ripple rings share one pool of 16 slots, the same way the burst lights do.

### Smoke

Each burst leaves a smoke puff that drifts downwind and fades away. Smoke also builds
up in a low **haze** over the water: a sheet of drifting noise just above the surface
that gets thicker with every burst and slowly clears. The burst lights and mortar
flashes light it up, which adds a lot of depth to the scene during a busy finale.

### Bloom and tone mapping

The whole scene renders in HDR: sparks, flashes and reflections can be many times
brighter than "white". After the scene is drawn, three passes run:

1. **Brightness clamp.** At the moment a shell bursts, hundreds of additive spark heads
   sit on the same pixel. Left alone, that pixel is bright enough that the bloom
   spreads it into a visible square (the hard edge of its blur kernel). So the
   brightest values are compressed smoothly first.
2. **Bloom.** Anything brighter than the twilight sky glows; the sky itself stays
   crisp.
3. **Tone mapping.** ACES filmic tone mapping brings it all down to screen range.

### Sound

Every sound is synthesised when it plays, using the Web Audio API.

**Each burst** has up to four layers:

- **Crack:** a sharp burst of white noise for the moment the shell ruptures.
- **Boom:** low-pass-filtered brown noise for the deep body of the explosion.
- **Thump:** a falling low-frequency tone you feel more than hear.
- **Shell-specific tail:** scattered crackles for crackle shells, or a soft sparkling
  hiss for willows and palms.

How loud and deep each one is depends on the shell size.

**Salutes** have a sound of their own, not a louder version of the regular report. A big
salute heard from across a lake is a deep, concussive thud, felt in the chest as much
as heard: distance strips most of the crack away. So nearly all of its energy is below
150 Hz:

- **Blast wave:** an N-wave, an instant jump to full pressure, a straight fall to
  underpressure and a snap back. Its length sets its pitch. This one is about 30 ms
  (longer for bigger shells), which makes a low thud; a few milliseconds would be a crack.
- **Pressure pulse:** a sine falling from about 50 Hz to 25 Hz, the part you feel. It's
  softly saturated, which adds harmonics at 50–150 Hz so laptop and phone speakers that
  can't play 30 Hz still carry the weight.
- **Boom:** heavy low-passed brown noise that hits at once and sinks over about a second.
- **Edge:** a brief, dull burst around 650 Hz, just enough that the onset lands as a hit.
- **Echoes:** five separate, low slapbacks off the water, the far shore and the hills to
  either side. Each one arrives later, quieter and duller, and from a different
  direction.
- **Roll:** a deep rumble that swells after the bang and rolls on for about four seconds.

The bang arrives 0.5–1 seconds after the flash, depending on distance, so you see it
before you hear it. That's about a third of the real speed-of-sound delay.

**Placement.** Each sound is panned left or right according to where the burst is
relative to the camera. It also arrives a little after the flash, and further-away
bursts arrive later. For regular shells the delay is shortened and capped at about a
third of a second, not real speed of sound, so it stays responsive; salutes use the
longer delay described above.

**The lake echo.** All of the sounds go through a convolution reverb. Its impulse
response is generated at startup: a 2.8-second decaying stereo noise tail, with an
early slapback that imitates the sound bouncing off the water.

**Launches and rockets.** Mortar launches make a low "thwump" and a whoosh of
propellant. Rocket barrages make a rising, whistling roar, with each rocket panned
across the stereo field.

**Countdown.** The last ten seconds before the New Year's midnight each get a short,
bell-like tick, higher for the final three.

**Mixing.** A compressor on the show's output keeps a 20-shell finale from clipping.
Its output is trimmed by about 6 dB to leave headroom for salutes. Salutes skip that
compressor and go through their own limiter, so they land about 8 dB louder than
the biggest 16" shell (momentary, K-weighted; about 13 dB unweighted), with peaks two
to three times higher. A final limiter on the output catches the moment a salute lands
in the middle of a finale.

---

## Finding your way around the code

`index.html` is about 5,800 lines: CSS and the control panel markup at the top, then
one module script divided into sections by banner comments.

| Section | Line | What's in it |
|---|---|---|
| Configuration & state | 750 | Show settings, shell types, rare colours, pictures, the two colour palettes |
| Audio engine | 857 | The Web Audio synth: reports, salutes, crackles, launches, rocket whooshes, lake reverb |
| Scene & renderer | 1485 | Camera, orbit controls, bloom and the brightness clamp, reflection target, burst-light pool |
| Sky | 1620 | Sky gradient, sunset afterglow, moon, salute sky flash |
| Stars | 1757 | The twinkling starfield |
| Clouds | 1849 | The lit, drifting cloud layer |
| Shoreline | 1993 | The layered hills along the far shore |
| Waterfront & barges | 2078 | Merged city and town buildings, the window shader, landmarks, bridge and train, Ferris wheel, marina, traffic, aircraft, crowd flashes, cabin lights, the launch barges |
| **Water** | 3053 | **The lake shader:** waves, wind, reflection streaks, Fresnel, ripples, foam |
| Smoke haze | 3413 | The low smoke layer over the water |
| Particle engine | 3492 | Spark arrays, head and trail rendering, flashes, smoke puffs |
| Shells & rockets | 3772 | Launch ballistics, all the burst types, picture shells, salutes, barrages, volleys, finale |
| Midnight drone show | 4575 | The countdown clock, text-to-drone formations, the swarm, the midnight finale, the test clock |
| Click to launch | 4991 | Turning a click into a burst position |
| UI | 5024 | Panel bindings, mode switching, the midnight test, keyboard shortcuts |
| Loop | 5261 | Per-frame simulation, auto show, the two-pass render |

The water shader is the most rewarding place to experiment. Its comments point out
the values that control how rough the water is, how long the reflection streaks are,
and how patchy the wind is.

---

## Licence

[MIT](LICENSE)
