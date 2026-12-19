Create a 3D motorcycle racing game "Moto Rush" in a single HTML file using Three.js (three@0.160.0 via import map from jsDelivr, plus EffectComposer, UnrealBloomPass and OutputPass). Build everything with code: no external models, textures or images. Generate all textures procedurally.

GARAGE (start screen)
- A showroom with a rotating bike on a turntable, spotlights and a reflective floor. Drag to rotate the bike.
- Pick 1 of 4 bikes, each with different stats (top speed, acceleration, handling, braking) shown as bars: a Sport bike, a Naked bike, a Cruiser and a Dirt bike. Each is built from code with a distinct shape, wheels with spokes, a fork, an engine, an exhaust, a tank, a seat and lights.
- Customisation: a colour picker for the body, a second colour for the stripes and wheels, a finish toggle (Gloss / Matte / Metallic / Chrome), 4 decal patterns (flames, racing stripes, camo, checkers), a rider suit colour, a helmet colour, and a number plate (type 0-99). Changes show instantly on the bike. Save the choices in memory and show them on the race bike.

RACE
- Pick a track: City Night (neon streets), Desert Canyon and Forest Rain. Each is a closed loop of about 1 km (use a spline) with banked curves, a start line, checkpoints, road markings, barriers and scenery (buildings, cacti, pine trees), all instanced.
- 3 laps, 7 AI riders plus the player on a grid start, with a 3-2-1-GO countdown.
- Player controls: W or Up to accelerate, S or Down to brake, A/D or the arrows to steer and lean, Space for nitro (a bar that refills slowly), Shift for a handbrake slide. On mobile: left/right touch buttons, a gas button and a nitro button.
- Physics: speed with acceleration and drag, lean angle that follows steering (the bike and the rider visibly lean into curves), grip loss on grass and sand (slows down), a wheelie on a hard launch, and light collisions with other bikes and barriers.

AI RIDERS
- Each AI follows the track spline with its own racing line, speed limit and skill, and slows down before sharp corners.
- Difficulty (Easy / Medium / Hard) changes their top speed, mistakes and aggression. Rubber-banding is subtle: the AI helps keep the race close without cheating obviously.
- Behaviours: overtaking, blocking, using nitro on straights, sometimes taking a wide turn or a small crash and recovering. They avoid each other and never drive through barriers or the player.
- Each AI has a name, a different bike colour and a rider number.

HUD
- Speedometer, gear, nitro bar, lap counter, position (e.g. 3/8), a lap timer with the best lap, a mini-map with all the riders as coloured dots, and "WRONG WAY" and "OVERTAKE!" messages.

LOOK AND FEEL
- Soft shadows, motion blur or speed lines at high speed, a camera shake and FOV change with nitro, sparks when the footpeg scrapes in a lean, tyre smoke on slides and skid marks on the road, a flame from the exhaust, headlight beams at night, and wind and engine sound using the Web Audio API, with a mute button.
- Weather and time per track: neon night, desert sunset, forest rain with wet road reflections.

CAMERAS (keys 1-4 and buttons, with smooth transitions)
1. Chase cam behind the bike  2. Helmet cam (first-person with the handlebars)  3. Side cam  4. Top-down. Add a TV-style replay cam that shows overtakes and crashes in slow motion.

CRASH
- A hard crash into a barrier throws the rider off the bike with ragdoll-like physics and a slow-motion moment. The player respawns on the track after 2 seconds with a time penalty.

ENDING
- After the last lap, the camera swings around the finish line. A podium with the top 3 riders and their bikes appears, with confetti, the results table and the best lap, plus Race Again and Garage buttons.

QUALITY
- ACES tone mapping, bloom on lights and nitro flames, instancing for scenery and particles, 60 fps, responsive on desktop and mobile with no overlapping UI, resize handled, no console errors. Deliver complete working code with no placeholders.
