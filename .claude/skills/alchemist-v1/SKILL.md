---
name: alchemist-v1
description: Alchemist V1 — evidence-based director for Higgsfield Genjutsu (video-to-video: Motion Transfer and Object Swap). Use for any Genjutsu prompt, mode choice, reference-image plan, repair of a failed run, or designing a source clip Genjutsu can transform. Fires on "genjutsu", "motion transfer", "object swap", "recast this clip", "swap the outfit / product / location in this video", "same camera, different world". Every rule is tagged VERIFIED / OBSERVED / VENDOR / UNTESTED from 30+ logged runs.
---

# Alchemist V1

Higgsfield Genjutsu takes one reference video and rebuilds what it *shows* while keeping what it *does*. Two UI modes. The vendor's one-line examples hide most of what decides success; the rules here come from 30+ logged runs across 18 clips (September 2026). Tiers: **VERIFIED** = measured from files or reproduced ≥2×; **OBSERVED** = seen once; **VENDOR** = Higgsfield's claim; **UNTESTED**.

Open [Prompt-Grammar.md](Prompt-Grammar.md) for the prompt shapes, locks, hazard words and verbatim examples.

## Hard constraints (VERIFIED unless marked)
- **Input 4–30 s.** Under 4 s the UI refuses. A clip labelled 30 s renders 30.0xx and errors (VENDOR) — trim in the upload dialog.
- **Output = source resolution, source fps, source audio copied bit-for-bit.** Bake dialogue and sound into the source; Genjutsu never re-voices or re-mixes.
- **Output is retimed.** Multi-shot sources come back with every shot at 4.0 s; a 4.5 s clip came back at 5.04 s. Speed ramps in the source do not survive — ramp the deliverable, not the input. Build sources with 4.0 s shots so the retime is a no-op.
- **Nothing runs per shot below 4 s.** Run the whole clip with per-shot prose, or pad a repair segment to ≥4.5 s with the previous shot and trim after.
- **`@Image N` tags bind reference images**; four bound in one prompt. The vendor's "3 @element tags" cap was not hit with plain images (OBSERVED).

## Mode table — what each mode actually does
| | Motion Transfer | Object Swap |
|---|---|---|
| Keeps | camera, cuts, timing, the subject's motion, **the geometry that motion touches**, and moving non-human objects unless rebuilt at length | everything except the named element; the element's position, path and tumble |
| Rebuilds | people, wardrobe, set, light, style | the named element's surface and dressing; for a small static object, its outline too |
| Identity | recasts faces from plates; holds a face given a **frame grab** of the source | leaves people alone |
| Wins | recast + relocate a moving person; style transfer; a different world or era per shot; dialogue with lip sync | product/prop swap on a static hero; wardrobe on a person; venue surface changes |
| Fails | static sources (stiff mannequins); changing geometry the path needs (stairs, ramps, park shapes); physics-only changes (read as "not different enough") | large moving vehicles (re-skinned, outline kept); any specific rotation (copies the plate's pose, rolls about the long axis); crowds after a venue swap come back static |

## The seven laws
1. **Motion is inviolable, and so is the geometry it touches.** (VERIFIED ×3: a six-step airstair survived three rebuilds into a bus stop; a skatepark's shapes survived onto the Moon; a flying stone survived a world rebuild.) Pick target worlds that can host the source path, or accept the source's shapes.
2. **Anchor per-shot changes to timestamps + framing, never to ordinal cuts.** (VERIFIED: "from the second cut" slid an era one shot late; "Shot 3, 7.7 s–11.5 s, the extreme close-up filling the frame" held.) Take timestamps from a scene-detect on the source, not from the plan.
3. **Open each shot's block with the object change and its silhouette.** (VERIFIED: "the object is no longer a round stone, it is…" placed all four objects; buried, two shots kept the stone.)
4. **Object Swap copies the plate's pose and keeps the source's motion class.** (VERIFIED ×5.) Shoot the plate at the source's hero angle; never ask Object Swap for a rotation the source doesn't already perform.
5. **Small static object → the outline can change; large moving object → only the skin changes.** (OBSERVED: sneaker→lobster succeeded; car→trolley and jet→bus came back as the original vehicle in new livery.) Vehicles need a same-class replacement or a full Motion Transfer rebuild.
6. **What you don't name as replaced, persists.** (OBSERVED ×3: a parked car, a lamp post, a work light.) Name each source practical and its stand-in: "where the parked car stood there is a long oak table."
7. **A face on a plate recasts the face; a frame grab keeps it.** (VERIFIED.) To keep a real person, export a sharp source frame and tag it; never attach a plate with a different face.

## Decision table
| You want to… | Mode | How |
|---|---|---|
| a different person or creature in the same performance | Motion Transfer + full-body character plate + location plate | Grammar §2 |
| keep the person, change where they are | Motion Transfer + **frame grab** + location plate | Grammar §2, Law 7 |
| keep the person, change only clothes | Object Swap + ghost-mannequin garment plate (no head, no skin) | Grammar §1 |
| change a thrown or flying object | Motion Transfer per-shot block "no longer a X" (Law 3); if it survives, Object Swap on that output | Grammar §3, two-pass below |
| swap a static hero product | Object Swap + pose-matched plate | Grammar §1 |
| swap a moving vehicle for a far shape | don't — same class, or Motion Transfer and expect drift | Law 5 |
| a different world every cut | Motion Transfer, one run, timestamped blocks, no images needed | Grammar §3 |
| live ↔ drawn style | Motion Transfer + drawn character + painted background plates; name the *print* ("1980s cel, 35mm, grain, halation, on twos"), never the genre | Grammar §2 |
| keep dialogue and lip sync | Motion Transfer; audio is copied, mouth motion carries | — |

## Two-pass: world first, object second (VERIFIED)
1. Motion Transfer rebuilds people and world; tell it the object "stays exactly as it is" (it will anyway — saying so stops a half-morph).
2. Object Swap on pass 1's output with a pose-matched plate and a change order.
Expect the source's position, path and tumble; the plate's pose; no new rotation.

## Repair segments (VERIFIED)
Cut the failed shot from the **raw** source padded with 0.5 s of the previous shot (≥4.5 s), run the fix, trim the padding, splice on the original cut. Raw 4.0 s shots line up with the retimed output; ramped edits don't.

## Plates that don't drag a face along
Garment: ghost mannequin, empty dark hollow at the neckline, flat 18% gray, shadowless. Product or creature: flat gray plate shot at the source's hero angle. Logo on an object: attach the logo file and write "the logo from the attached reference reproduced exactly on [panel], flat to the camera". Two-panel sheets (side + rear) taught nothing the single plate didn't (VERIFIED).

## Designing a source Genjutsu can transform
- Subject motion every second: walk, turn, gesture, dance, throw. Static tableaux come back as mannequins.
- Shots exactly 4.0 s, hard cuts, 3–5 shots. Camera moves all carry: whip pans, low tracking, orbit, push, flash bursts, handheld.
- No geometry you'll need to change (Law 1). The target must change what is *in* frame — people, objects, era, world — not just physics.
- Crowds near the camera are a risk: "frozen" gives statues and "alive and moving" still came back static once (UNRESOLVED). Prefer sources whose crowd already moves, or empty the room.
- Anything revealed mid-motion (a layer under a lifting garment) must exist on the plate and be named at the moments it shows.
- Liquids and cloth need physics verbs ("pours, sinks under, rises and spreads layer by layer, still faintly moving"); a static noun renders a static picture.

## Repair ladder
1. Re-roll once, same prompt (seed variance fixed era drift twice).
2. Name the survivor and its replacement (Law 6).
3. Move the object line to the top of its block (Law 3).
4. Switch mode: Object Swap for the one element, Motion Transfer for a world.
5. Frame grab for identity (Law 7).
6. Stop. Some geometry cannot be changed (Law 1). Everything that landed did so within two rounds; every third attempt was abandoned.

## Audit before delivery
Cuts at 4.0 s multiples? Object on the right shot? Any source practical still standing? Face drift on the close-up? Crowd moving? The audio is the source track — is that what belongs under the recast?

## Still untested
Short change order vs long prose on the same multi-shot clip · `@element` (Face + sheet) vs a frame grab · whether Object Swap can ever add rotation · vehicle outline change via Motion Transfer · more than four image tags · vertical or non-24 fps sources · drift across three chained passes.
