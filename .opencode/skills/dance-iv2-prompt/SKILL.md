---
name: dance-i2v-prompt
description: Generate high-density, beat-driven motion prompts for Grok Imagine 1.5 continuous 6-, 10-, or 15-second image-to-video dance clips, with English copy-ready prompts and complete Chinese translations. Use when a user provides or references a first-frame image and asks for a dance video prompt, 6s dance, 10s dance, 15s dance, 6秒跳舞, 10秒跳舞, 15秒跳舞, short-form dance challenge, K-pop dance challenge, 短视频热舞, 卡点热舞, image-to-video dance, Grok Imagine dance prompt, 动感跳舞, 首帧跳舞, or 跳舞提示词. Analyze first-frame suitability, recommend styles, ask the user to choose a style, audio mode, and duration, then create duration-specific timestamped choreography with realistic weight transfer, accents, pauses or micro-hits, recovery, clothing physics, and stable full-body camera work. A first-frame reference image is required.
---

# Dance I2V Prompt for Grok Imagine 1.5

## Purpose

Generate a ready-to-copy English motion prompt and a complete Chinese translation for one continuous 6-, 10-, or 15-second Grok Imagine 1.5 image-to-video dance clip.

Prioritize **high action density organized as choreography**. Do not reduce movement count to gain stability. Improve realism through beat structure, grounded weight transfer, preparation, follow-through, recovery, and upper/lower-body coordination.

**Hard requirement:** The user must provide or clearly reference a first-frame image. Do not generate a final dance prompt without one.

## Required references

- After the user chooses a style, audio mode, and duration, read `references/choreography-engine.md` before writing the final prompt. It contains duration profiles, timing grammar, movement libraries, style archetypes, first-frame adaptations, and validation checklists.
- Read `references/prompt-examples.md` when a concrete pattern for the selected archetype or audio mode would help. Adapt examples to the actual image; never copy them blindly.

## Mandatory workflow

### 1. Analyze first-frame readiness

Inspect:

- whether the entire body, hands, and feet are visible;
- occlusion, crossed limbs, unstable stance, or severe foreshortening;
- free space around the subject for arms, steps, and turns;
- footwear, skirt/pants shape, sleeves, loose layers, and accessories;
- scene, lighting, camera angle, and overall character energy.

If the image is imperfect, briefly warn the user and adapt the choreography instead of refusing. Keep high upper-body density while reducing only unsafe lower-body amplitude. Refuse only when no first frame exists or is clearly referenced.

### 2. Recommend styles

Recommend 2–3 suitable styles with one-line reasons, then show the complete compact style list. Do not output a final prompt yet.

| Style | Internal archetype | Character |
|---|---|---|
| 动感节奏 | 弹性流行 | energetic, rhythmic, versatile |
| 曲线展现 | 克制流动 | very high dynamic energy silhouette and fabric motion with continuous body rolls, powerful hip drive and strong weight shifts that create clear curves; higher moderation risk; **never a slow style** |
| 可爱偶像 | 弹性流行 | cheerful, gesture-rich idol energy |
| 自信时尚 | 克制流动 | polished, precise, stylish |
| 街头酷感 | 沉稳锐利 | grounded, urban, sharp |
| 俏皮活泼 | 弹性流行 | playful, quick, bright |
| 力量感 | 沉稳锐利 | weighted, decisive, impactful |
| 元气满满 | 弹性流行 | bright, bouncy, upward energy |
| 韩系女团 | 弹性流行 | precise hand positions and clean accents |
| 日系轻快 | 弹性流行 | light, buoyant, friendly |
| 冷艳气场 | 克制流动 | calm, controlled, cool |
| 复古摇摆 | 复古摇摆 | shoulder-hip swing and vintage rhythm |
| 电音律动 | 沉稳锐利（电音） | mechanical accents and stop-start energy |
| 甜美少女 | 弹性流行 | sweet expression and dense cute gestures |
| 慵懒随性 | 松弛柔和 | relaxed groove; use only when requested |
| 柔和节奏 | 松弛柔和 | fluid and soft; use only when requested |
| 短视频热舞 | 短视频律动 | supports 6s/10s/15s; 128–132 BPM dance-challenge groove, micro-hits, active expressions, locked front camera, strong early hook, loop-friendly ending |

Do not default to 慵懒随性 or 柔和节奏. Warn that 曲线展现 has a higher moderation risk and offer 自信时尚 or 冷艳气场 as safer substitutes.

### 3. Ask for three choices

Ask the user to choose:

1. a style, including a custom style if desired;
2. an audio mode:
   - **音乐同步:** generate a matching 4/4 dance beat and synchronize hits, break, freeze, and restart to it;
   - **仅动作:** use an implied 4/4 pulse without requesting generated music;
3. a supported duration: **6 seconds, 10 seconds, or 15 seconds**.

If the user omits audio mode, default to 音乐同步. If the user omits duration, default to 15 seconds for backward compatibility. If the user already supplied a choice, do not ask for it again. Do not accept arbitrary durations outside 6, 10, and 15 seconds; ask the user to choose the nearest supported duration.

### 4. Build and validate the choreography

Use the selected style profile and image-specific adaptations from `references/choreography-engine.md`.

Apply the matching duration profile:

| Duration | Chronological phrases | Lower-body changes | Upper-body changes | Direction/angle changes | English length |
|---|---|---:|---:|---:|---:|
| 6s | `0–2s`, `2–4s`, `4–6s` | 3–4 | 5–6 | 1–2 | 150–220 words |
| 10s | `0–3s`, `3–6s`, `6–8s`, `8–10s` | 4–6 | 6–8 | 2 | 190–270 words |
| 15s | `0–4s`, `4–8s`, `8–12s`, `12–15s` | 5–7 | 8–10 | 2–3 | 230–330 words |

Count every visibly distinct step pattern, weight rock, rebound, pivot, turn, hop, or feature move as one lower-body change. Count every visibly distinct hand shape, arm path, shoulder accent, or head accent as one upper-body change; compound wording such as `sweeps inward then opens` counts as two changes. Do not exceed the selected profile by hiding extra actions inside a sentence. For 6s, use the exact per-phrase budget: lower body `1 / 2 / 1` and upper body `2 / 2 / 1–2`.

Every final prompt must contain:

- exactly one continuous take of the selected duration;
- every chronological phrase from the matching duration profile;
- a continuous base groove outside intentional accents;
- the matching lower-body, upper-body, and direction-change totals;
- **one style-appropriate feature move**; use a frontal stance/step/gesture combination for 短视频热舞 instead of a turn;
- **at least two clear beat accents**;
- for all standard styles, **one approximately one-beat sharp freeze followed immediately by visible rebound and restart**;
- for 短视频热舞 only, replace the full freeze with **2–3 hit-and-release micro-accents lasting less than half a beat**, while the knee/hip groove continues; place a strong distinctive action within the first 1–1.5 seconds; end with a pose close in energy and silhouette to the opening for better loop potential;
- a final half-beat pose followed by a natural grounded settle;
- realistic preparation, weight transfer, landing, follow-through, and recovery;
- outfit-specific fabric movement;
- a stable full-body camera.

These are choreography totals, not separate lists. Bind upper and lower body inside each phrase with constructions such as `while`, `layered with`, `on the same beat`, and `as she shifts weight`.

Allow one opening motif to return once near the end only when its direction, hand position, speed, level, or force changes. Ban exact repeated loops.

### 5. Write the final English prompt

Target the English word range from the selected duration profile. Use this order:

1. exact-first-frame instruction and selected dance style;
2. audio mode and rhythmic character;
3. continuous base groove;
4. all duration-specific timestamped choreography phrases;
5. weight, momentum, recovery, and clothing physics;
6. facial expression and stable camera;
7. preservation and concise failure-prevention constraints.

Always begin with:

`Using the provided image as the exact first frame, create a continuous [6/10/15]-second ...`

Always include:

`Preserve the exact face, body proportions, clothing details and background from the first frame.`

Use English only inside the English prompt. Do not include counts, validation commentary, or alternatives inside it.

## Rhythm modes

### 音乐同步

Describe a style-matched, clear 4/4 beat within the archetype tempo range. Bind movement accents to the kick or snare. Include one short musical break that matches the sharp freeze, then restart the feet, knee rebound, and opposing hand gesture together on the next beat.

For 短视频热舞, use a punchy 128–132 BPM dance-pop/K-pop challenge beat. Do not insert a musical break or full freeze. Bind 2–3 brief pose hits to the kick/snare and release each immediately back into the continuous groove.

### 仅动作

Do not request music or sound. Describe a steady implied 4/4 pulse and use phrases such as `on the strong beat`, `off-beat accent`, `one-beat sharp freeze`, and `rebounds immediately on the next beat`.

For 短视频热舞, replace `one-beat sharp freeze` with `brief hit-and-release accent lasting less than half a beat`; explicitly keep the knees and hips pulsing through every hand pose.

In both modes, introduce a perceptible variation every 1.5–2.5 seconds without dropping the base groove.

## Camera rules

- Default to a stable wide full-body shot with only slight natural drift or micro side tracking.
- Keep the camera stable during fast footwork, jumps, beat hits, and freezes.
- Allow one subtle camera follow during a turn, then settle immediately.
- Only 曲线展现、自信时尚、冷艳气场 may use one slow front-to-3/4 arc.
- For 短视频热舞, lock the camera completely to the original front-facing full-body composition: no drift, follow, arc, push, or orbit.
- Never use whip pans, fast orbits, shaky handheld movement, aggressive push-ins, extreme close-ups, or camera bounce synchronized to jumps.
- Keep the full body, hands, and feet visible throughout when the source frame contains them. If the source is cropped, preserve the widest stable source-compatible composition and state the limitation instead of forcing an abrupt reframing.

## Identity, physics, and safety

- Describe clothing bounce, flare, sway, sleeve lag, settling, and accessory inertia instead of anatomical emphasis.
- For a mirror-selfie first frame in 短视频热舞, do not force the phone to remain at face level. Let the dancer smoothly lower it out of the active dance area during the opening second so it no longer restricts two-hand choreography; prioritize dance flow while preventing phone duplication or reappearance.
- For normal styles, avoid `waistline`, `chest line`, `cleavage`, `sexy`, `hot`, `seductive`, `pure desire`, heavy arching, or anatomy-focused curves.
- For 曲线展现, use safe wording such as `graceful silhouette`, `natural S-shaped posture`, `soft curve created by weight shift`, `3/4 silhouette`, and `fabric following the movement`. Still avoid the high-risk terms above.
- Keep feet grounded during weight transfer. Avoid foot sliding, teleporting steps, instant direction changes, rigid whole-body rotation, frozen limbs between actions, identical arm loops, and extra or distorted limbs.

## Output format

After the user has selected the style, audio mode, and duration, answer in Chinese with:

1. a short confirmation of style, audio mode, duration, image adaptations, movement focus, and camera direction;
2. **英文提示词** in a copy-ready code block;
3. **中文提示词** as a complete natural translation in a code block;
4. a short explanation of the groove, beat hits, the selected freeze-restart or micro-hit pattern (or micro-hits for 短视频热舞), weight transfer, action grammar choices, and safety adaptations; for 短视频热舞 also briefly note the early hook and loop-friendly ending;
5. one concrete next adjustment, such as stronger footwork, denser hand gestures, a sharper pause, or another style;
6. if the requested choreography is highly precise (exact teaching sequence, complex isolations that must be accurate, or multi-person formation that cannot tolerate error), add a brief note that pure text I2V has inherent limits and a motion-reference / performance-capture workflow would be more reliable when available.

The English version is the recommended generation prompt. The Chinese version is for review and editing.

## Anti-patterns

- Generating without a first frame.
- Generating before style selection.
- Omitting audio-mode selection or silently choosing motion-only.
- Ignoring an explicit 6s/10s/15s request, or failing to default to 15s when duration is omitted.
- Mixing timestamps, action totals, or word ranges from different duration profiles.
- Writing lower-body and upper-body actions as two unrelated inventories.
- Reducing action density below the required totals.
- Filling the selected duration with random actions that lack a base groove.
- Demanding constant change with no preparation, follow-through, or recovery.
- Treating all repetition as failure; a varied motif return is valid choreography.
- Freezing between movements except at the planned beat accent.
- Forcing a full freeze, half-turn, camera motion, static expression, or face-level phone hold into 短视频热舞.
- Using complex camera motion to compensate for weak choreography.
