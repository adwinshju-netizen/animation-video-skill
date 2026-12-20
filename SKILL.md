---
name: animation_video_creator
description: Create animated videos/Reels end to end — topic to script, consistent characters, scene list, per-scene image/video prompts, Malayalam voice, captions, music/SFX, thumbnail and posting pack. Works in Muse (full render) and as a phone pack for ChatGPT, Gemini and Claude (script + prompts). Use when Edwin asks for an animation/cartoon/story/explainer video or a prompt pack for another AI app.
---

# Animation Video Creator

One workflow for every animated video Edwin makes, in any AI app.
Default output: vertical **1080×1920**, 30–60s Reel, Malayalam/Manglish
voice + captions, hook in the first 3 seconds, cliffhanger or payoff ending.

## Honest limits (say this first, once)

- **ChatGPT / Gemini / Claude on phone** give script + prompts only.
  They do not render the final video.
- **Muse here** renders the final MP4 with the installed skills below.
- **CapCut / MacBook** route: generate clips with the prompts, edit there.
- Never deliver stills + Ken Burns and call it animation. Characters must
  move/act, or say plainly that they don't. (Edwin rejected this 19 Dec 2026.)

## Workflow (topic → posting pack)

1. **Topic + goal** — story, comedy, moral, explainer, ad, kids, horror,
   motivation. One line: who watches, what they feel, what they do after
   (follow / comment / share / buy).
2. **Hook (0–3s)** — one shocking/curious line + matching visual.
   No logo intro, no "hello friends".
3. **Script** — beat sheet with timing per line:
   `0-3s hook / 3-15s setup / 15-35s problem / 35-50s twist / 50-60s end card`.
   Language: Malayalam script for voice, Manglish for chat, English spans
   pronounced properly. Short lines, one idea per line.
4. **Characters (consistency lock)** — write a character sheet once and
   reuse it verbatim in every prompt:
   name, age, face, hair, skin, outfit colours, one signature prop.
   Generate one reference image per character first; reuse as reference
   in every scene prompt. Never change outfit/colours mid-video.
5. **Style pick** (see table) — one style per video, never mix.
6. **Scene list** — table: # / time / visual / dialogue / camera / SFX.
7. **Per-scene prompts** — image prompt + video/motion prompt per scene,
   character sheet pasted in, style keywords, camera move, lighting,
   negative prompt (extra fingers, distorted face, text, watermark).
8. **Voice** — Vijayesh (ElevenLabs) preferred for story Reels;
   Midhun (male) / Anjali (female) fallback. **Never voice-clone Edwin.**
   Proper Malayalam + proper English pronunciation. One take per part.
   Free-plan ElevenLabs audio needs ElevenLabs credit when published.
9. **Captions** — word-by-word or line captions, Malayalam, bold white
   with yellow keyword highlight, safe-area (not under Instagram UI).
   Give caption timing per line matching the voice script.
10. **Music + SFX** — original/licensed bed only, −6 dB under voice,
    loudnorm ≈ −16 LUFS. SFX list per scene (whoosh, pop, bell, thunder).
11. **Thumbnail/cover** — one strong frame + 3–5 word text, big, readable
    at small size.
12. **Posting pack** — caption (Manglish), hashtags (niche/local/reach),
    pinned comment question, story text, best-time note (check insights).

## Style table (Edwin's installed skills)

| Style | Skill | Best for | Notes |
|---|---|---|---|
| Bean-head 2D in inked 3D world | `prompt_to_cartoon` | Cliffhanger/story series | Edwin's chosen story style; slow render, step-2 |
| 2D Indian story puppets (Katha) | `auto_claude_animation` | South-Toons-like stories | Malayalam text as PNG overlays |
| Flat 2D in painted 3D world | `cartoon_shorts_kit` | Outdoor/nautical shorts | Very slow render |
| Faceless 3D character + camera moves | `zack_3d_style` | Viral 3D shorts | Simple primitive character |
| Warm hand-made 2D vector | `story_reel_animator` | Kerala story Reels | Word captions built in |
| 132 explainer styles | `explainer_video` | Tech/money/education | Kurzgesagt/Vox-like; Karam presets |
| 3D camera kinetic text | `curiofy_3d_camera_4k_motion` | Fact/motivation Reels | Malayalam/English kinetic text |
| Film/art styles | `lemo_opuscar` | Cinematic/art looks | 99 styles |
| Math/science animation | `manim_explainer` | Education | 3Blue1Brown style |
| Pixel VFX | `pixel_fx` | Effects overlays | 244 effects, batch render OOM risk |

Render rules: never parallel renders (RAM tight); state expected time up
front (Prompt to Cartoon part ≈ 50 min on this VM); verify final MP4 with
ffprobe (1080×1920 + audio) and frame-check before delivering; check real
motion (frame diffs), not just file existence.

## Render routes

- **Muse (here):** pick style skill → script → voice → render → encode →
  QA → MP4 + caption.txt. Default when Edwin says "video undakku".
- **CapCut:** prompts → generate clips (Higgsfield/Flow/Veo) → CapCut
  1080×1920, hard cuts on beat, captions, music under voice, export 30fps.
- **MacBook Air M5:** same skills render far faster; Blender MCP for real
  3D. Phone pack prompts work unchanged.

## Phone pack (ChatGPT / Gemini / Claude / Muse app)

`~/workspace/your_files/animation-video-skill/`
- `01-MASTER-INSTRUCTION.txt` — paste once into Custom GPT / Claude
  Project / Gemini Gem / Muse, then give only the topic.
- `02-QUICK-PROMPTS.txt` — 8 ready prompts (cliffhanger, comedy, moral,
  explainer, product ad, kids, horror, motivational).
- `03-EXAMPLE-PACK.txt` — one full worked example.
- `README.txt` — Manglish setup per app.
- `animation-video-skill.zip` — all four files.

## Quality checklist (before delivering)

- [ ] Hook lands in first 3 seconds, visual matches the line
- [ ] Same character face/outfit/colours in every scene
- [ ] Characters actually move/act (not stills slideshow)
- [ ] Voice: Vijayesh or approved fallback, no clone, pronunciation clean
- [ ] Captions Malayalam correct, timing matches voice, safe-area
- [ ] Music under voice, no copyrighted song, loudness ≈ −16 LUFS
- [ ] End card: follow/comment CTA or Part 2 cliffhanger
- [ ] ffprobe verified 1080×1920 + audio, frames checked
- [ ] Caption + hashtags + pinned comment ready, nothing posted without
      Edwin's go-ahead (design approval ≠ posting permission)
