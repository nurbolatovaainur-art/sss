---
name: cinema-studio-4
description: Higgsfield Cinema Studio 4 director's panel reference (genres, camera stock, lenses, focal length, aperture, tempo, lighting, and proven recipes) for generating AI video with the Higgsfield/Seedance platform. Use this skill whenever the user asks to plan, direct, or configure a video/clip in Cinema Studio 4, Higgsfield, or Seedance — including choosing a genre, camera, lens, focal length, aperture (f-stop), tempo, lighting, era, emotion tags, or color palette for a shot. Also trigger whenever the user describes a scene or shot and wants it turned into a "recipe" (genre + camera + lens + mm + f-stop + tempo) or asks "what settings should I use for X shot", even if they don't name Cinema Studio 4 explicitly. Always consult this skill before recommending Cinema Studio 4 panel settings — do not guess these values from memory.
---

# Cinema Studio 4 — Director's Panel Reference

Higgsfield Cinema Studio 4 is a full director's panel applied at generation time on top of Seedance 2.5. The user sets the *look* via dropdowns (genre, camera, lens, focal length, aperture, tempo, lighting, era, emotion, palette); the **prompt only needs to describe what happens in the scene** — the panel handles all technical/cinematographic direction.

**Whenever the user wants to plan a shot, always work through the panel settings first (using the tables and recipes below), then write the scene-only prompt.** Don't skip straight to writing a prompt without picking these settings.

## The 5-Step Order (always follow this sequence)

1. **Genre** — pick first, it shapes everything downstream
2. **Camera → Lens → Aperture → Palette** — the physical image
3. **Tempo** — the edit rhythm
4. **Emotion tags** — on each character (`@character Emotion`)
5. **Prompt** — just the scene; the panel already did the technical direction

If the user gives you a shot idea, walk through steps 1–4 explicitly (state the chosen genre/camera/lens/mm/f-stop/tempo/emotion/palette) before drafting the scene prompt in step 5.

---

## 1. Genres — the biggest lever, set this first

Same prompt + different genre = a different film. Genre changes light, blocking, motion, and pacing.

| Genre | What it does |
|---|---|
| General | No genre logic — your prompt drives everything |
| Action | Camera glued to the moving subject, tight framing on motion |
| Epic | Wide compositions, the environment IS the subject |
| Drama | Camera closer and longer, held moments, light on faces |
| Comedy | Open framing, room for performers to react |
| Horror | Off-angles, withheld light, unease before anything happens |
| Noir | Hard shadow, high contrast, light carved into the frame |

## 2. Camera styles (the "film stock")

| Camera | Look | Use for |
|---|---|---|
| Modern | Clean high-res digital | Commercials, tech, contemporary |
| 35mm Film | Grain, analog warmth | "Real cinema" feel — most movie work |
| 8mm Film | Soft, low-res home-movie texture | Memories, flashbacks, nostalgia |
| DV Camcorder | Flat color, tape artifacts | Found footage, 90s/2000s realism, horror |

## 3. Lenses

| Lens | Character | Best with |
|---|---|---|
| Clean Sharp | Sharp, max resolution, zero personality | Modern camera, commercial/tech, Action |
| Anamorphic | Oval bokeh, horizontal flares, prestige look | 35mm Film, Epic, Action |
| Vintage Anamorphic | Lower contrast, chromatic aberration, old-glass flaws | Drama, Noir, period pieces |
| Warm Vintage | Diffusion, blooming highlights, gentle skin | Intimate drama, beauty, romance |
| Halation Vintage | Red-tinged glow around highlights | Nostalgia, dreamy, night neon |

## 4. Focal lengths — emotional distance, not just zoom

**Rule of thumb: wider = the world matters; longer = the person matters.**

| mm | Feel | Use for |
|---|---|---|
| 8mm | Extreme wide, distorted, whole world in frame | Establishing shots, POV, surreal — avoid faces up close |
| 14mm | Wide but controlled | Action, chases, landscapes where environment matters |
| 35mm | Natural human eye — the cinematic default | Dialogue, street scenes, medium shots, "safe" choice |
| 50mm | Intimate, subject separates from background | Portraits, emotional beats, subject dominates |
| 75mm | Compressed, background pulled close, flattering | Close-ups, reactions, beauty shots, dense look |

## 5. Aperture (depth of field)

| f-stop | Effect | Pair with |
|---|---|---|
| f/1.4 | Wide open — background melts away, subject isolated | 50–75mm portraits, low light, intimacy |
| f/4 | Moderate — subject sharp, context still readable | The default for most shots, action |
| f/11 | Deep focus — everything sharp front-to-back | 8–14mm wides, landscapes, Epic |

## 6. Tempo (edit pacing as a control)

- **Chaotic** — fast, disorienting cuts. For action, fights.
- **Dynamic** — energetic but readable. For commercials, music videos.
- **Calm** — long takes, moments play out. For drama, documentary.
- **Single Shot** — one continuous take, no cuts. For product reveals, immersion (hardest to nail).

---

## 7. Proven recipes (Higgsfield's own worked examples)

Use these as the default starting point whenever the user's shot matches one of these categories.

| You want | Genre | Camera | Lens | mm | f | Tempo |
|---|---|---|---|---|---|---|
| War / gritty combat | Action | 35mm Film | Clean Sharp | 14mm | f/4 | Chaotic |
| Car chase / rally | Action | 35mm Film | Anamorphic | 14mm | f/4 | Chaotic |
| Epic fantasy battle | Epic | 35mm Film | Anamorphic | 35mm | f/4 | Dynamic |
| Tense drama | Drama | 35mm Film | Vintage Anamorphic | 50mm | f/1.4–f/4 | Calm |
| Noir thriller | Noir | 35mm Film | Vintage Anamorphic | 35–50mm | f/4 | Calm |
| Horror | Horror | DV Camcorder or 35mm Vintage glass | — | 14–35mm | f/4 | Calm to Chaotic |
| Clean commercial / product | General | Modern | Clean Sharp | 35–50mm | f/4 | Single Shot |
| Intimate portrait / beauty | Drama | 35mm Film | Warm Vintage | 50–75mm | f/1.4 | Calm |
| Music video | Action/General | Modern | Anamorphic | 14–35mm | f/4 | Dynamic |
| Landscape / establishing | Epic | 35mm Film | Anamorphic | 8–14mm | f/11 | Calm |

**Higgsfield's own example drama config:** 35mm Film + Vintage Anamorphic + f/4 Moderate + Nostalgic Blue palette.

---

## 8. The extras that finish the look

**Lighting**
- **Contre-jour** — warm backlit halo, golden hour, romance
- **Soft Cross** — half-lit face, interrogation / drama tension
- **Practicals** — only in-frame lights (candles, neon, headlights)
- **Window** — natural daylight interiors
- **Overhead Fall** — temples, high ceilings, institutional spaces
- **Silhouette** — shape-only storytelling against a bright background

**Era selector** — 60s / 80s / 90s / 2000s / 2020s. Grain, color, and lens character auto-match the decade.

**Emotion Wheel** — tag `@character Emotion` (Hope, Anger, Joy, Trust, Fear, Surprise, Sadness, Disgust) at 3 intensity levels so faces stop defaulting to neutral.

**Color Palette** — 50+ presets (Film Colors, Nostalgic Blue, Black Gloss, Candy Pink...). For a blue/red look: Cold Steel-style blues + warm practical reds via Practicals lighting.

---

## Platform notes

- Clips up to 30 seconds, up to 50 references, Video Extend (forward / backward / bridge), Acting Console (Emotion Wheel), and 30+ camera movement presets.
- Multi-model support: **Seedance 2.5 runs natively inside Cinema Studio 4** — keep Seedance-style prompting per shot while using the CS4 panel for cast, grade, and pacing. If the user also has a Seedance prompt-writing skill/workflow enabled, combine both: use CS4 panel settings from this file for genre/camera/lens/mm/f/tempo/lighting/palette, and Seedance conventions for the scene-description prompt itself.

## Sources
higgsfield.ai/blog/cinema-studio-4-0 · higgsfield.ai/blog/cinema-studio-3.5-full-tutorial · Higgsfield Help Center
