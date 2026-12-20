# Prompt Grammar — Alchemist V1

Two grammars, chosen by how much changes. Both end with a lock. Both avoid the hazard words in §5.

## 1. Change order — one element (Object Swap)
Pattern (VERIFIED on a product swap and a wardrobe swap):
`Replace [the source element] with [the target] from @Image 1, [size relative to the source], [where it sits / the path it follows] exactly as the source did, [one or two behaviours the target adds]. [What must not change about the person, if any.] Everything else stays exactly identical to the original video — [list: the set, the light, the camera and its motion, every cut].`

- Pointer plus behaviour, not a re-description of the plate — the pixels carry the look.
- Always a size clause ("the same overall size as the sneaker").
- Never ask for a rotation; state "the same path and the same rotation as the source object".
- Wardrobe: "She herself does not change in any way: the same face, skin, hair, body, height, expression, gaze, walk."

## 2. Recast — single continuous scene (Motion Transfer)
`Keep [camera movement, cuts, timing, the subject's every movement — list the beats]; recast [the subject] as [target] from @Image 1 [doing the same beats] in [location] from @Image 2. [Map each source practical to its replacement: "the sodium lamp becomes…", "where the parked car stood there is…"]. [Light register]. [Bans]. Photoreal, cinematic anamorphic, film grain, no on-screen text.`

- Name the beats you care about (the jab, the pivot turn, the sunglasses lift). Named beats survive; unnamed ones drift.
- Map practicals explicitly (Law 6), then close the door: "Nothing modern remains in frame: no car, no street, no lamp post."
- Keeping a real person: "keep the woman herself exactly as she is in @Image 1: the same face, hair, sunglasses, coat…" with @Image 1 a frame grab from the source.
- Style transfer names the print, not the genre: "1980s hand-painted cel, 35 mm print, soft grain, gate weave, halation, animate on twos, smear frames" beat "anime style" outright.
- Liquids and cloth need physics verbs; a revealed layer (a bra under a lifting hoodie) must exist on the plate and be named at the moments it shows.
- Dialogue: audio is copied regardless; name the words only if the mouth must match a changed line.

## 3. Per-shot blocks — a different world, era or object per cut (Motion Transfer)
Opener:
`Keep the camera movement, the framing, the timing, every hard cut, [the slow motion], [the subject's] exact positions and movements and the [object]'s exact path and rotation in every shot; rebuild the world, the costumes and the [object] so that each shot is [a later century / a different place], [continuity clause: "the same two men carried through history"].`
One block per shot, in order:
`Shot N, [t0] s to [t1] s, [the recognisable framing — "the side view tracking the object", "the extreme close-up filling the frame", "the low shot following the object toward the man"]: [FIRST the object or subject change with its silhouette — "the object is no longer a round stone, it is the flint hand-axe from @Image 1, the haft and head both visible as it spins on the stone's path"]; [then the person — "the far figure is the same younger man as…"]; [then the ground and world]; [light].`
Close:
`[identity clause across shots]. [Bans: "No flags, no emblems, no armbands, no insignia in any shot."] Photoreal, cinematic anamorphic, film grain, no on-screen text.`

- Timestamps from `ffmpeg -vf "select='gt(scene,0.05)',showinfo"` on the source, never from the plan.
- Block order: object → person → world → light. The object line is the one that fails when buried.
- A shot may stay "unchanged" — say so in its block.
- This grammar is long by design. A one-sentence change order works for a single element; it does not place five worlds on five shots (VERIFIED both ways).

## 4. Locks
- Object Swap: list the untouched things by name; a bare "everything else" is weaker.
- Motion Transfer: lock the *kept* things (camera, cuts, timing, named beats) — the scene is meant to change.
- Survivors: "there is no car, no vehicle of any kind and no headlights anywhere in the picture."

## 5. Bans and hazard words (OBSERVED)
- Always "no on-screen text"; with any quoted string, "no subtitles, no on-screen text anywhere in the clip" (a quoted line summons captions — VENDOR, confirmed).
- Any uniformed era: "no flag, no patch, no badge, no armband, no insignia of any kind." An unqualified "red-and-white armband" rendered a hate symbol.
- "cart" reads as "car" → say "supermarket trolley". "security guard", "staff", "checkout" spawned police. "frozen" gives statues.
- Source-side (Seedance) NSFW filter tripped on car prompts dense with "shot", "whip", "gloves", an engine model name and a described driver; "Segment", "panning quickly", tinted windows and no driver passed.

## 6. Verbatim examples from successful runs

Object Swap, static hero product → creature:
```
Replace the sneaker with the live lobster from @Image 1, the same overall size as the sneaker, sitting on the plinth in exactly the sneaker's place and orientation — its head where the toe is, its tail where the heel is — in every shot. It is alive: its antennae sweep slowly, its claws lift and open once in the orbit shot, its legs shift, its tail flexes once in the top-down shot, and in the final dolly-zoom it raises both claws toward the lens; otherwise it holds its place on the plinth. The lobster's glossy red shell catches the key light and the rim flare exactly as the sneaker's red knit did. Everything else stays exactly identical to the original video — the plinth, the black cove, the floor reflection, the haze, the lights and flares, the camera and its motion, every cut.
```

Motion Transfer, recast with dialogue and a labelled product:
```
Keep the camera, both hard cuts, the timing, the lip sync and every facial expression, eyebrow lift, nod, smile and gesture exactly; recast the man as the alien from @Image 1 sitting at the counter of the kitchen from @Image 2, and make it a cheerful, deadpan commercial. The alien speaks the same words with the same mouth movements, the small laugh creasing its big black eyes at the same moment, its brow ridge lifting where the man's eyebrow lifts. The can in its hand is the same slim aluminium can but matte grey with a single bold black wordmark reading HUMAN, a plain water-drop icon under the word; it opens with the same crack and mist at the same moment and is raised to the lens at the same moment. The kitchen window on the left shows a green sky with two moons; the lemons become small glowing blue fruit in the bowl, the chrome kettle becomes a small silver domed appliance with a blinking light. Soft daylight from the same side. The alien wears a plain white crew-neck t-shirt exactly like the man's. Photoreal, warm and bright, film grain, no subtitles, no on-screen text other than the word HUMAN on the can.
```

Motion Transfer, per-shot eras with tagged objects (placed four eras on four shots; the fifth shot stays unchanged):
```
Keep the camera movement, the framing, the timing, every hard cut, the slow motion, both men's exact positions, stances and facial movements and the thrown object's exact path and tumbling rotation in every shot; rebuild the world, the costumes and the thrown object so that each shot is a later century than the one before, the same two men carried through history, and the thrown object changes its shape completely at every cut. Shot 1, 0s to 3.9s, the wide two-shot of the throw: unchanged, two cavemen on a dust flat, a grey stone thrown. Shot 2, 3.9s to 7.7s, the side view tracking the object through the air: the object is no longer a round stone, it is the flint hand-axe from @Image 1, the haft and the head both clearly visible as it spins end over end on the stone's path; the far figure is the same younger man as an Iron Age warrior in a riveted blackened mail shirt over a quilted grey wool gambeson, dark wool trousers wrapped with leather straps, a rough brown cloak pinned at the shoulder; the ground is a grey shingle beach at the foot of a misty fjord, wet stones and black seaweed, a tarred longboat prow at the left, a black pine slope and a wooden palisade on the headland behind, cold flat overcast light and drizzle. Shot 3, 7.7s to 11.5s, the extreme close-up of the object filling the frame: the object is no longer a stone, it is the lit molotov cocktail from @Image 3, the amber fuel sloshing and splashing against the inside of the glass in slow motion as the bottle turns on the stone's path, the burning rag in its neck trailing a slow ribbon of flame and black smoke, the glass catching the light; behind it, soft and out of focus, a ruined 1944 European city street, cobbles under brick rubble, a burned-out tram on its side, bullet-pocked façades, plaster dust drifting where the desert dust drifted, smoke-yellowed overcast light; the blurred figure is the same man in a plain dark wool overcoat with no markings. Shot 4, 11.5s to 15.2s, the low shot following the object toward the man as he grows in frame: the object is no longer a stone, it is the fragmentation grenade from @Image 2, pin pulled, the steel spoon flying free beside it on the stone's path; the man is the same man as a present-day soldier in a plain tan plate carrier with magazine pouches over plain sand-coloured fatigues and a plain tan combat helmet, no flag, no patch, no badge, no armband, no insignia of any kind anywhere on him, his eyes widening and his mouth opening exactly as the caveman's do; the ground is a dusty mud-brick village street in a desert, a plain sand-coloured armoured vehicle parked behind him with an open door, a bare ochre ridge beyond, hard white noon light. Shot 5, 15.2s to the end, the profile close-up with the man's face entering from frame right: the object is the plasma grenade from @Image 4, its violet seams pulsing, turning on the stone's path and reaching the bridge of the man's nose on the final frame exactly as the stone does; the man is the same man, head bare, in a segmented matte gunmetal composite hardsuit with thin violet light seams along the collar and shoulder plates; the setting is an open landing platform on the night side of an orbital station, welded steel deck with worn hazard striping, stacked cargo containers, a low rail and beyond it the black of space with a planet's lit limb curving low in the frame, a hard sun raking in from the left with razor-sharp shadows and no haze. The receiving man has the same face and the same body in every era, his scar through the left eyebrow visible in every shot. No flags, no emblems, no armbands, no insignia in any shot. Photoreal, cinematic anamorphic, film grain, no on-screen text.
```
