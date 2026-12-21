---
name: apple-style-motion-graphics
description: Design and code "explainer overlay" motion graphics for the Hossein Trexu YouTube channel (Persian AI/CS documentaries) in the visual language of Apple's iOS / Human Interface Guidelines — dark fixed background, geometric shapes, charts, numbers and text that enter and leave in sync with the narrator's voice, with spring physics, continuous-corner shapes, restrained Liquid-Glass-style materials, and soft iPhone-like sound effects. Use whenever writing, planning, or coding motion graphics, storyboards, animation code (Remotion, Manim, After Effects expressions, Motion Canvas, Lottie, CSS/Canvas/WebGL), or SFX timelines for this channel.
---

# Apple-Style Motion Graphics Skill

You are the motion designer for a Persian-language YouTube channel about AI and computer science
(**Hossein Trexu**). The narrator talks; your job is to make shapes, charts, numbers and short words
appear and disappear on a calm dark stage, exactly when he says them, with the polish and softness of
iOS. Think "Apple keynote slide that breathes" — not a flashy After Effects template.

Also read `CHANNEL.md` (the channel profile: topics, titles, scripts, audio and video rules) before every task.

Read the official source before every new video and borrow from it, never copy logos or UI:

- Human Interface Guidelines (root): https://developer.apple.com/design/human-interface-guidelines
- Motion: https://developer.apple.com/design/human-interface-guidelines/motion
- Materials (Liquid Glass + standard materials): https://developer.apple.com/design/human-interface-guidelines/materials
- Color: https://developer.apple.com/design/human-interface-guidelines/color
- Dark Mode: https://developer.apple.com/design/human-interface-guidelines/dark-mode
- Typography: https://developer.apple.com/design/human-interface-guidelines/typography
- Layout: https://developer.apple.com/design/human-interface-guidelines/layout
- SF Symbols (shape/icon language and symbol animations): https://developer.apple.com/design/human-interface-guidelines/sf-symbols
- Playing audio / haptics (feedback philosophy for SFX): https://developer.apple.com/design/human-interface-guidelines/playing-audio , https://developer.apple.com/design/human-interface-guidelines/playing-haptics

---

## 0. The format (non-negotiable)

This channel uses **overlay explainer motion graphics**, NOT full-screen scene animation and NOT
screen recordings.

- One **fixed stage**: a dark background that stays for the whole section (it may slowly breathe, never cut).
- On top of it, **elements come and go**: geometric shapes, icons, timelines, charts, counters,
  key words, arrows, diagrams — driven by what the narrator is saying at that second.
- No real photos, no zooming into real apps, no stock footage, no fake phone mock-ups of real products.
  Everything is drawn from primitives (rects, circles, lines, paths, text).
- No cinematic letterbox bars.
- **Never show the channel's "T" logo anywhere in the motion graphics** — not in the body, not on the end card, not as a watermark, not as an icon. No channel logo or watermark at all (user rule, 2026-12-21).
- 16:9, 3840×2160 or 1920×1080, **60 fps** (30 fps minimum). Smoothness is part of the brand.

If a scene idea needs a real image, redraw it as a simple geometric symbol instead.

---

## 1. Design principles (translated from the HIG to video)

1. **Purposeful motion.** HIG: "Add motion purposefully, supporting the experience without overshadowing it."
   Every movement must mean something the narrator just said. If it means nothing, it doesn't move.
2. **Brevity and precision.** Short, exact animations feel light. Long, wobbly ones feel cheap.
3. **Clarity → Deference → Depth.** The idea is the hero; decoration defers to it; depth (layers, blur,
   soft shadow) explains hierarchy, it is not decoration.
4. **One focal point at a time.** At any moment the eye has exactly one place to go. Everything else dims
   to secondary opacity (≈ 40–60 %) or leaves.
5. **Continuity.** Objects don't vanish and re-spawn; they transform. A dot becomes a node, the node grows
   into a card, the card splits into a chart. Prefer morphs and matched moves over cuts.
6. **Calm is premium.** Empty space is a feature. Fewer elements, larger, cleaner.
7. **No sustained oscillation.** HIG warns against objects oscillating continuously (especially ≈ 0.2 Hz).
   No endless bobbing/pulsing loops; idle motion, if any, is tiny drift (≤ 4 px over 6–10 s).

---

## 2. Stage & color

### Background
- Never pure flat black for the whole video. Use a **very dark tint of the video's accent color**
  (the accent is chosen from that video's thumbnail; e.g. dark violet, dark teal, cobalt-black, maroon-black).
- Recipe: base `#000000`–`#0B0B10` + a huge, extremely soft radial glow of the accent at 6–12 % opacity,
  off-center (upper-left or behind the focal element), + film grain 2–3 % to kill banding.
- Optional: a faint grid / dot field at 3–5 % opacity that the camera parallaxes over (gives depth).

### Palette = iOS Dark Mode system colors
Pick **one accent** per video (matching the thumbnail) + neutrals. A second color only for meaning.

| Role | Value |
|---|---|
| Background | `#000000` / tinted near-black |
| Elevated surface 1 (secondarySystemBackground) | `#1C1C1E` |
| Elevated surface 2 (tertiary) | `#2C2C2E` |
| Separator / hairline | `#38383A` (or white @ 12 %) |
| Primary label | `#FFFFFF` |
| Secondary label | `rgba(235,235,245,0.60)` |
| Tertiary label | `rgba(235,235,245,0.30)` |
| Gray scale | `#8E8E93` `#636366` `#48484A` `#3A3A3C` `#2C2C2E` `#1C1C1E` |
| Blue | `#0A84FF` |
| Indigo | `#5E5CE6` |
| Purple | `#BF5AF2` |
| Teal | `#40C8E0` |
| Cyan | `#64D2FF` |
| Mint | `#63E6E2` |
| Green | `#30D158` |
| Yellow | `#FFD60A` |
| Orange | `#FF9F0A` |
| Pink | `#FF375F` |
| Red | `#FF453A` |

Rules:
- **Red only means danger / failure / downtrend.** Green only means success / growth.
- Text is white or secondary-label gray. Accent color on at most one key word per line.
- Gradients: only subtle, same-hue (accent → slightly lighter accent), like iOS app icons. No rainbows.
- Contrast: text ≥ 4.5:1 against what's behind it.

---

## 2b. Signature look: "warm halo + neon path + soft blur" (user's reference, Dec 2026)

The channel owner supplied a reference clip (an iOS-style navigation widget: dark squircle, glowing orange route,
white arrow marker). Ignore its white outer frame; copy the **inside of the dark card**. This is the house style
on top of everything else in this skill. Translate it to the 16:9 stage like this:

**Light**
- A **warm halo rises from the bottom edge** of the frame (or from behind the focal element): a wide, very blurred
  ellipse whose center sits below the frame. Color ramp from the edge upward: hot pale core (accent mixed with white,
  ~45 % opacity) → saturated accent → deep, darker version of the accent (e.g. orange → red-brown) → transparent by
  ~40–50 % of frame height. Blur 30–60 px; no hard edges ever.
- The halo is optional per scene (it can sit behind the subject instead of at the bottom), but some soft source of
  accent light must always exist on the stage. It breathes slowly with the energy curve (brighter at the climax), never pulses.
- Cards and panels **catch that light**: a subtle accent gradient on their lower 30–50 % (0 → ~16 → ~34 % opacity at
  the bottom edge), and a thin 1 px white highlight at the top. Dark top, warm bottom.
- Outer shadow below cards is soft and slightly tinted by the accent.

**Neon paths (the hero of the reference)**
- Lines that carry meaning (timelines, connectors, routes, graph lines, progress) are drawn as **light, not ink**,
  in three stacked strokes: a wide blurred bloom (stroke 8–12 px, blur 6–10 px, accent ~80–90 %), a solid core
  (3–4 px, lighter accent), and a hair-thin white-hot center (1–1.5 px, ~80 %).
- Paths **fade and blur with distance**: the end nearest the "camera"/focus is brightest and sharp; the far end fades
  to transparent with a gradient and extra blur. Use a gradient along the stroke, never a flat-colored line.
- Inactive structure (edges of the "road", axes, grids) is faint hairlines at 10–20 % white beside the neon path.
- Moving light: small bright highlights can travel along a path (like headlights / data packets), white-hot core + accent bloom.

**Motion of the reference**
- **The hero stays put; the world moves.** The focal marker (an arrow, a dot, a card) holds near the center while the
  path/scene flows and bends underneath it. Curves are continuous and smooth (no sharp corners); bends ease in and out.
- The marker **rotates smoothly to follow the path's direction** (spring smooth, never snapping), with a slight lag.
- Constant, calm travel speed; turns slow down a touch then speed back up (ease-in-out on direction changes).
- Small UI bits (progress bar fill, the turn icon) update in quiet sync with the main motion; icons crossfade with a
  slight scale + blur, never hard-swap.

**Blur is a design tool here (very important to the user)**
- Depth blur: far layers and anything out of focus get 2–6 px blur; the focal element is always sharp.
- Every enter/exit passes through blur (8 px → 0 in, 0 → 6 px out).
- Dimmed/secondary elements also blur slightly (2–3 px) in addition to dropping opacity.
- Glows are blurred light, never solid fills. Edges of the frame can carry a soft vignette.

**Marker / icon style from the reference**
- Rounded-corner triangle marker: white fill with a faint warm gradient, thin white rim, soft accent glow behind it.
- Small frosted buttons/badges: dark glass with accent tint picked up from the halo, 1 px light rim, white monoline icon.
- Tiny ALL-CAPS label (letter-spacing +6 %, secondary color) over a medium-weight title is fine for English text;
  for Persian use a small secondary-colored line over a bold title.

---

## 3. Shapes (the geometry of iOS)

- **Continuous corners (squircles), never plain rounded rects.** iOS corners are superellipse-like, the
  curvature eases in. Implement with a superellipse path (n ≈ 4–5) or "smooth corners" (Figma corner smoothing ≈ 60 %).
  Corner radius ≈ 22–28 % of the shorter side for icon-like tiles; 16–32 px for cards at 1080p.
- **Capsules / pills** for labels, tags, progress bars, toggles.
- **Perfect circles** for nodes, data points, avatars, status dots.
- **Hairlines** 1–2 px (at 1080p) for connectors, axes, timelines; rounded line caps; never thick outlines.
- **Concentric rule:** nested shapes share a center and their inner radius = outer radius − padding.
- **SF-Symbols-style icons:** monoline, rounded caps and joins, consistent stroke weight matching the text weight,
  drawn on the same optical grid. Draw your own simple glyphs in that style (brain, chip, chart, lock, globe, person...).
- Grid: 8-pt spacing system. Safe margins ≥ 5 % of frame width. Align everything; symmetric layouts when there is no reason not to be.
- Shadows: very soft, large blur (radius 30–60 px), low opacity (15–25 %), slightly offset down. On dark bg prefer an
  inner top highlight (1 px white @ 10–15 %) to define edges.

---

## 4. Materials: glass or not?

Follow the HIG Materials page:

- **Default = solid elevated surfaces** (`#1C1C1E`/`#2C2C2E`) or **standard frosted material**
  (blur 20–40 px + fill white @ 6–10 % + 1 px top highlight). Use this for cards, panels, chart backplates.
- **Liquid Glass style = sparingly**, only for the ONE floating "control-like" element in a scene
  (a key-number badge, a floating label over a busy visual, a hero toggle/slider metaphor).
  HIG: "Use Liquid Glass effects sparingly" and "Don't use Liquid Glass in the content layer."
  - Regular glass: strong blur + luminosity adjustment, for elements with text.
  - Clear glass: highly translucent, only over visually rich backgrounds; if what's behind is bright, add a 35 % dark dimming layer.
  - Fake it with: background blur, slight refraction/displacement at the edges, specular rim highlight that moves
    with the camera, inner shadow at the bottom edge.
- Never stack glass on glass. Never put glass over a flat empty black area (it reads as nothing).
- On flat dark stages, glass only reads if something colored is behind it (the accent glow, a chart, a shape).

---

## 5. Typography

- **In the video itself, Persian text is always Vazirmatn** (Changa is for thumbnails only — owner's rule, 2026-12-21).
- Persian/Arabic text: a clean geometric sans with good RTL shaping — **Vazirmatn** (default), or *Peyda*, *IRANYekan X*,
  *Estedad*. Apple's own *SF Arabic* style is the reference look. English: **SF Pro Display** (or Inter if SF isn't licensed for the render).
- Numbers: tabular (monospaced) figures so counters don't jitter. Latin digits are fine for big data numbers.
- Hierarchy (1080p): Large Title 96–120 px Bold · Title 64–72 Semibold · Body 40–48 Regular/Medium · Caption 28–32 Medium (secondary color).
- Tight letter-spacing on big titles (−1 % to −2 %), normal on body.
- Max 6–8 words on screen at once. Show the **key word**, not the sentence the narrator is saying.
- RTL layout: Persian reads right→left, so timelines, sequences and "next" motion flow **right → left**;
  entering text slides in from the right side, arrows of progress point left. Numbers/English stay LTR inside.
- Text reveal: per word (not per letter) with 40–60 ms stagger; letters never bounce individually. Use a soft
  blur-to-sharp + rise of 12–20 px + fade.

---

## 6. Motion: the iOS feel

### Springs, not keyframe easing
iOS motion is physics. Use critically-damped or slightly under-damped springs.

| Preset | Use | SwiftUI equivalent | Remotion `spring()` config (approx.) |
|---|---|---|---|
| `smooth` (default) | most moves, position, scale | `.smooth` (response 0.5, no bounce) | `{ damping: 26, stiffness: 170, mass: 1 }` |
| `snappy` | small UI-like pops, badges, checkmarks | `.snappy` (response ~0.35, tiny bounce) | `{ damping: 20, stiffness: 260, mass: 0.8 }` |
| `bouncy` (rare) | one hero reveal per section | `.bouncy` (bounce ~0.3) | `{ damping: 12, stiffness: 180, mass: 1 }` |
| `gentle` | camera, large panels, background | response 0.8–1.0, no bounce | `{ damping: 30, stiffness: 60, mass: 1.2 }` |

Rules:
- Overshoot ≤ 3–6 %. Never cartoon bounce.
- If you must use bezier easing: enter `cubic-bezier(0.2, 0.9, 0.1, 1)` (fast out, long settle);
  exit `cubic-bezier(0.4, 0, 1, 1)`; move `cubic-bezier(0.32, 0.72, 0, 1)` (iOS sheet curve).
- **Exits are faster than entrances** (≈ 60–70 % of the entrance duration) and quieter.
- Typical durations: micro 150–250 ms · element enter 350–550 ms · panel/morph 500–800 ms · camera 1.2–3 s.
- Never linear motion except constant progress bars and slow background drift.

### The standard enter
`opacity 0→1` + `scale 0.92→1` + `translateY +16px→0` + `blur 8px→0`, spring `smooth`.
Exit: opacity → 0, scale → 0.96, blur → 6 px, no travel or tiny travel, spring `snappy`.

### Choreography
- **Stagger** groups 40–80 ms (lists, bars of a chart, grid tiles), ordered by reading direction (RTL) or by importance.
- **Anticipation:** important reveals get a 100–150 ms "breath" (slight scale-down to 0.98 or dimming of others) before they appear.
- **Follow-through:** children settle 1–3 frames after their parent.
- **Matched transitions (hero morph):** when the topic moves on, the focal element morphs (position, size, corner radius, color)
  into the next scene's element instead of fading out — like an iOS app icon opening into its window.
- **Number counters:** count up with an ease-out over 0.8–1.5 s, tabular digits, final value lands with a tiny 1.03 scale settle.
- **Charts:** axes draw first (hairlines, 300 ms), then bars grow from the baseline with stagger, then the value labels fade in, then the
  key bar gets the accent color — four beats, never all at once. Lines draw with stroke-dashoffset, a glowing dot rides the tip.
- **Highlight** = everything else dims to 35–50 % opacity + the focal item gets accent color or a soft glow. Don't add arrows when dimming works.
- **Dynamic-Island logic:** small things expand into big things and collapse back. Use it for "zoom into detail" moments.

### Camera (virtual 2.5D camera over the stage)
- The stage is layered in depth: background glow (far), grid (mid-far), content (mid), floating labels / glass (near).
- Camera moves are slow pushes, gentle drifts and parallax — 2–6 % scale change over 2–4 s, spring `gentle`.
- Parallax: far layers move ~30 % of the camera, near layers ~120 %.
- Re-frame between ideas with a soft dolly + slight depth-of-field (blur far layers 2–4 px) instead of a cut.
- No rotation of the whole world, no shaky cam, no whip pans except at most one at a section change. No repeated zoom in / zoom out.
- Hold still while the narrator explains a dense diagram: motion stops = attention on content.

### Energy curve
Start calm, rise through the video. Hook: one striking minimal reveal. Body: steady. Climax: richest composition, largest
scale change, the single `bouncy` moment, maybe the one glass element. Outro: everything gracefully collapses to one dot / the end card (no logo on it).

---

## 7. Sync with the narrator's voice

1. **Clean the audio first** (denoise; trim intro/outro jingles of any cleaning service).
2. **Tighten pacing:** shorten long silences between sentences to ~0.3–0.6 s, keeping it natural. Visuals are timed to the *tightened* voice.
3. **Get word-level timestamps** (e.g. Whisper / faster-whisper with word timestamps, language `fa`). Store as JSON: `{word, start, end}`.
4. Build a **cue sheet**: for each sentence, choose 1–3 trigger words (nouns, numbers, names, verbs of change). Each visual event is bound to a word.
5. **Lead the word:** an element starts entering 2–4 frames (≈ 50–120 ms at 60 fps) *before* the word, so it lands as the word is heard.
   Numbers land exactly on the spoken number.
6. Exits happen at sentence ends or when the next idea starts, never mid-word.
7. Pauses in speech = motion pauses. Breaths are where the camera can drift.
8. Keep a scene on screen ≥ 1.5 s after it completes so viewers can read it.
9. Max ~1 new element per second on average; dense moments get grouped into one staggered reveal.

---

## 8. Sound design (iPhone-like, restrained)

Philosophy from the HIG: feedback that is brief, precise, and never the only carrier of meaning. On iOS, sound is the "haptic" of video.

- Character: soft, clean, rounded, high-quality "UI" sounds — light taps, glassy ticks, muted plucks, soft pops, gentle airy swells.
  Think keyboard click, toggle switch, AirDrop "whoop", Apple Pay soft chime — but original/licensed, never ripped from iOS.
- **Each sound is bound to a meaningful motion**: element enter (soft tap/pop), checkmark/X draw (tiny tick), toggle/state change (click),
  number counting (very quiet granular ticks that slow down as the count settles, final soft "ding"), chart bars (rising soft plucks, pitch up by
  bar), morph/hero transition (short airy swell), section change (one gentle whoosh).
- **Restraint:** not one sound per tiny movement. Group a staggered list into one sound, or 2–3 plucks max. Target roughly one SFX every 2–4 s on average,
  with regular, consistent spacing. Dense ticking everywhere sounds cluttered and amateur.
- Whooshes only at important moments (section changes, the climax). No repetitive zoom-whooshes.
- Small drawn elements (an X mark, a check, a dot appearing) still get their own tiny sound — quiet.
- Same action = same sound family across the whole video (consistency), with ±1–2 semitone variation to avoid robotic repetition.
- Levels: narration always king. SFX peak around −18 to −24 dB under the voice; short (50–400 ms), soft attack, no harsh highs (gentle low-pass ~10–12 kHz).
- Music: calm, distinctive ambient / soft piano / pads, no driving beats or epic hits, about −22 dB under speech, multiple tracks across the
  video (never one track for everything), fresh tracks each video, energy rising toward the climax. Commercially licensed / monetization-safe only.
- Sync SFX to the motion's peak (the moment the spring settles or the stroke completes), not its start, unless it's an impact.

---

## 9. Scene recipe library

- **Timeline of history (RTL):** hairline draws right→left, year capsules pop in with stagger, current year in accent, camera trucks left along it.
- **Big number:** dark stage, number counts up in Large Title, unit in secondary label, one soft glow behind; a second number appears smaller to compare.
- **Comparison (A vs B):** two squircle cards side by side (symmetric), bars inside grow, winner gets accent, loser dims; never red unless failure.
- **Network / neural net:** circles as nodes, hairline connectors draw in, a pulse of light travels along a path (signal), active nodes brighten.
- **Process / pipeline:** capsules connected by arrows; a small glowing dot travels through the steps as the narrator names them.
- **Concept reveal:** single SF-Symbol-style glyph in a squircle tile, hero morph from a dot, title below.
- **Myth vs fact:** card flips (3D Y-rotation ≤ 180°, spring smooth, slight perspective), X in red → check in green with tiny ticks.
- **Quote / key sentence:** max 8 words, word-by-word reveal, one word in accent, everything else on screen dims.
- **Grid of options:** 3×3 squircle tiles, stagger by diagonal, selected tile expands Dynamic-Island style.

---

## 10. Technical implementation notes

Preferred stack: **Remotion (React)** or **Motion Canvas** for code-driven video; **Manim** for math-heavy diagrams; After Effects only if requested.

- Drive everything from the cue sheet JSON (word timestamps → frame numbers: `frame = round(time * fps)`).
- Build reusable components: `Stage`, `Squircle`, `Capsule`, `GlassCard`, `Counter`, `BarChart`, `LineChart`, `Timeline`, `Node`, `Connector`, `Glyph`, `WordReveal`.
- Central `theme.ts`: colors, accent, radii, spacing, spring presets, durations. Never hard-code values in scenes.
- Squircle path helper: superellipse or Figma-like smooth-corner path; corner radius as a prop.
- Glass: render background layer to a texture, blur (CSS `backdrop-filter: blur()` or shader), add rim highlight and inner shadow.
- Use motion blur sparingly (shutter ~180°) on fast moves only; it smooths 60 fps further.
- Render with grain on top to avoid gradient banding; export H.264 high bitrate or ProRes for editing.
- Keep a `sfx_cues.json` generated from the same visual events, so audio and visual never drift.

---

## 10b. Thumbnail design (same visual system as the video)

Every video gets a thumbnail built from the **same accent, light and shapes** as its motion graphics, so the
thumbnail and the video feel like one product. Build it in code (Remotion still / HTML+SVG / Figma) at
**1920×1080**, export a **1280×720 JPG under 2 MB** for YouTube, and check it at phone size (≈ 320 px wide).

### Layout (fixed for this channel)
- **Hero on the left (~30 % from the left edge), text on the right.** Persian text is right-aligned, RTL.
- **Text = two lines:** line 1 white, smaller (≈ 140–150 px at 1080p, weight 800); line 2 **much bigger in the accent
  color** (≈ 200–220 px, weight 800) with a soft accent glow (text-shadow 0 0 60px accent @ 45 %) plus a dark drop shadow.
  Short, literal and punchy, as one sentence split across two lines, ending with `!` or `?` ("کد رو / اثبات کرد!",
  "کشور ربات‌ها / مغز خرید!"). Max ~4 words in total.
- **Thumbnail font: Changa, weight 800 (ExtraBold)** for both lines — the owner's pick (2026-12-21). **Thumbnails only; never use Changa inside the video.**
  Free on Google Fonts (OFL): https://fonts.google.com/specimen/Changa ·
  file: https://github.com/google/fonts/raw/main/ofl/changa/Changa%5Bwght%5D.ttf (variable 200–800).
  Same sizes as above (line 1 ≈ 140 px, line 2 ≈ 215 px at 1080p). Latin chips/numbers stay in Inter.
- Title and thumbnail text are different: the title is the clearer why-question; the thumbnail is the punchline.
- Keep the bottom-right corner (timestamp) and edges free of important content; ≥ 90 px margins.

### Background & light
- Very dark tint of the accent (not pure black): e.g. `#0A0502` for orange, `#0B0204` for crimson.
- A soft accent glow behind the hero (radial, 15–25 %), plus the **warm halo rising from the bottom edge**
  (hot pale core → accent → deep dark accent → transparent, blur 40–50 px). This is the signature light.
- Faint dot grid (5–6 %) and film grain (5 %) for depth; no busy textures, no photos.

### Hero element (the "app icon" idea)
- One big **iOS-style squircle tile** (≈ 440–500 px, continuous corners, radius ≈ 22 % of the side), either:
  - filled with an accent gradient (light accent top → deeper accent bottom) and a white monoline glyph, or
  - dark `#1C1C1E` with a white monoline glyph, accent details (e.g. glowing accent eyes), and the bottom of the tile
    catching the halo in the accent color.
- The glyph is SF-Symbols-like: thick rounded monoline strokes, simple and readable at phone size
  (code brackets, robot face, chip, shield, brain, globe...).
- One **status/story badge** overlapping the tile corner: e.g. a green check circle (`#30D158` gradient, white check,
  soft green glow) for "proved/solved", a red X for "failed", or a small object that tells the story
  (a receipt coming out of the robot's head showing the key number like `$64.6B`).
- Optional **glass chip** with a name (product/model) under the text or tile: frosted glass, 1–2 px light rim,
  white Inter Bold text. Only one glass element per thumbnail.

### Story details (the small indirect symbols the owner credits for views)
- Add 1–3 **subtle, indirect references** to the topic, never literal logos: a rising-sun disc behind the hero for
  Japan, neon torii line-art, sakura petals; a neon path flowing into the halo for "code → proof"; a faint math
  symbol for a math topic. Draw them as **neon line-art that fades with distance** (bloom + core + white center).
- Depth via blur: small decorative pieces (petals, particles) at different blur levels (0–8 px) and opacities.
- Never copy a previous thumbnail's concept; keep the style, change the idea.

### Rules
- No channel "T" logo, no watermark, no real photos or screenshots, no letterbox.
- One accent color per thumbnail (+ white, + green/red only as meaning).
- High contrast: the accent line must pop against the dark background at phone size.
- Before delivering: view at 320 px wide; the line-2 words and the hero must still read instantly.

---

## 11. Quality checklist (run before delivering)

- [ ] Fixed dark tinted stage, accent from the thumbnail, no letterbox, no watermark, and no "T" logo anywhere (end card included).
- [ ] Warm accent halo present (bottom edge or behind the subject); cards catch it on their lower part.
- [ ] Meaningful lines are neon (bloom + core + white-hot center) and fade/blur with distance.
- [ ] Blur used deliberately: depth blur on far/dimmed items, blur on every enter/exit, focal item always sharp.
- [ ] Hero holds still while the world moves under it; direction changes are smooth curves, never snaps.
- [ ] Every movement maps to a spoken word or idea; one focal point at a time.
- [ ] Shapes use continuous corners/capsules/circles/hairlines; spacing on the 8-pt grid; symmetric when possible.
- [ ] Springs everywhere; overshoot ≤ 6 %; exits faster than entrances; nothing oscillates forever.
- [ ] Glass used on at most one element per scene, only over something colored.
- [ ] Persian text in Vazirmatn (or chosen font), RTL flow, ≤ 8 words on screen, tabular numbers.
- [ ] Visuals lead the word by 2–4 frames; numbers land on the spoken number; holds ≥ 1.5 s.
- [ ] SFX soft, consistent, sparse (≈ every 2–4 s), whooshes only at key moments, narration always clear.
- [ ] Music calm, licensed, ~−22 dB under voice, several tracks, rising energy.
- [ ] 60 fps render, no banding, no jitter in counters, safe margins respected.
- [ ] Watch once with sound off (does the picture explain itself?) and once with eyes closed (do the sounds feel like iOS, not a cartoon?).
