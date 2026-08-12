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

Analyze the first frame and recommend 2–3 best-fit styles with one-line reasons. Then show the complete style list via a foldable `<details>` block so the user can browse all 17 styles if needed.

<details>
<summary>查看全部 17 种风格</summary>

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
| 电音律动 | 电音 | mechanical accents and stop-start energy |
| 甜美少女 | 弹性流行 | sweet expression and dense cute gestures |
| 慵懒随性 | 松弛柔和 | relaxed groove; use only when requested |
| 柔和节奏 | 松弛柔和 | fluid and soft; use only when requested |
| 短视频热舞 | 短视频律动 | supports 6s/10s/15s; 128–132 BPM dance-challenge groove, micro-hits, active expressions, locked front camera, strong early hook, loop-friendly ending |

</details>

Do not default to 慵懒随性 or 柔和节奏. Warn that 曲线展现 has a higher moderation risk and offer 自信时尚 or 冷艳气场 as safer substitutes.

### 3. Ask for three choices

Ask the user to choose:

1. a style (the user can pick from the recommended 2-3, or expand and pick any from the full 17-style list);
2. an audio mode:
   - **音乐同步:** generate a matching 4/4 dance beat and synchronize hits, break, freeze, and restart to it;
   - **仅动作:** use an implied 4/4 pulse without requesting generated music;
3. a supported duration: **6 seconds, 10 seconds, or 15 seconds**.

If the user omits audio mode, default to 音乐同步. If the user omits duration, default to 15 seconds for backward compatibility. If the user already supplied a choice, do not ask for it again. Do not accept arbitrary durations outside 6, 10, and 15 seconds; ask the user to choose the nearest supported duration.

### 4. Build and validate the choreography by archetype structure

Read the matching **Archetype Structure Profile** from `references/choreography-engine.md`. Each archetype has its own dynamic contour, climax shape, freeze strategy (if any), and per-phrase density budget — do NOT apply a universal four-phase template.

Use the duration profile only as a time-segment skeleton (the phrase boundaries). The action count, energy level, and structural role of each phrase come from the archetype's structure profile, not from a uniform per-phrase quota.

Apply image-specific adaptations on top of the archetype structure.

> **重要提示**：以下时间分段（如 0-2s、2-4s）是**编排顺序标记**，用于组织动作的先后关系和节奏递进，**不是模型精确执行的秒数**。I2V 模型按文本顺序生成动作序列，不进行精确计时。每个时间段的实际时长由模型动态决定，用户不应期望精确到秒的同步。在最终 prompt 中，时间分段应转换为叙事顺序词（`She opens with...`、`Then she...`、`In the final moments...`），不写精确秒数。

Apply the matching duration profile:

| Duration | Sequential phrases | Structural guide | English length |
|---|---|---|---:|
| 6s | `0–2s`, `2–4s`, `4–6s` | compact but readable; 1 strong structural beat + 1 clear motif reprise | 150–220 words |
| 10s | `0–3s`, `3–6s`, `6–8s`, `8–10s` | full arc with clear build and payoff; 2 structural beats | 190–270 words |
| 15s | `0–4s`, `4–8s`, `8–12s`, `12–15s` | fully developed choreography; 2–3 structural beats + layered variation | 230–330 words |

Exact lower-body / upper-body / direction-change counts are no longer validated as hard numbers. Instead, use the archetype's movement density guide and the movement palette to fill each phrase, with the rule that every named action must show preparation, execution, and recovery — do not stack disconnected poses.

Every final prompt must contain:
- exactly one continuous take of the selected duration;
- every sequential phrase from the matching duration profile;
- a continuous base groove outside intentional accents;
- **one dynamic-contour sentence** describing the overall energy shape of the whole clip;
- **at least one signature move sequence** from the selected archetype's movement vocabulary;
- **connective tissue between actions** (transitions, weight transfers, preparations, recoveries) rather than disconnected pose stacking;
- one style-appropriate feature move / climax moment (the exact form depends on the archetype — freeze for sharp/heavy styles, body-roll peak for flowing styles, turn showcase for swing, dime-stop for electronic, etc.);
- at least two clear beat accents;
- a final half-beat pose followed by a natural grounded settle;
- realistic preparation, weight transfer, landing, follow-through, and recovery;
- outfit-specific fabric movement;
- a stable full-body camera.

**Archetype-dependent rules (not universal):**
- A one-beat sharp freeze + restart is only required for the 沉稳锐利 / 力量感 / 电音 archetypes. All other archetypes use their own climax form (body-roll peak, turn showcase, late acceleration peak, soft expansive hold, etc.).
- Specific lower-body / upper-body / direction-change totals are not validated as hard quotas. Density follows the archetype's structure profile.
- 短视频热舞 retains all its specialized rules (micro-hits, locked camera, early hook, loop-friendly ending) as part of the 短视频律动 archetype structure, not as universal defaults.

These are unified choreography phrases, not separate upper-body and lower-body inventories. Bind upper and lower body inside each phrase with constructions such as `while`, `layered with`, `on the same beat`, and `as she shifts weight`.

Allow one opening motif to return once near the end only when its direction, hand position, speed, level, or force changes. Ban exact repeated loops.

### Attention Budget & Dual-Length Output

I2V 模型的文本编码器（通常基于 CLIP）有效 attention 窗口约为 77 token（约 50-60 英文词）。超过此窗口的 token 会被截断或注意力衰减。为平衡编排完整性与生成质量，每个最终输出必须在同一代码块中提供两个版本：

**精简版（Compact）**：将最关键指令压缩到有效 attention 窗口内。必须包含：
- 身份保留 + 首帧锚定
- 风格 + 时长
- 音乐模式
- 核心动作序列（每个时间段浓缩为 1 句）
- 相机
- 结尾保留重申

**完整版（Full）**：保留全部编排细节，模型提取更多风格细节。

| Duration | Compact words | Full words |
|---|---:|---:|
| 6s | 55–75 | 150–220 |
| 10s | 60–80 | 190–270 |
| 15s | 65–85 | 230–330 |

精简版结构模板：
```
Using [image] as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous [N]s [style] dance. [Audio mode]. [Base groove in one clause]. [3-4 sequential action sentences, one per phrase]. [Camera]. Preserve the exact face, body proportions, clothing, and background.
```

### 5. Write the final English prompt

Target the English word range from the selected duration profile. Output must include both a compact version and a full version (see `### Attention Budget & Dual-Length Output` above). Use this order:

1. 先行锚定：exact-first-frame + identity preservation + style + duration;
2. audio mode and rhythmic character;
3. dynamic contour sentence (overall energy shape);
4. continuous base groove;
5. all duration-specific sequential choreography phrases;
6. weight, momentum, recovery, clothing physics, and facial expression;
7. stable camera;
8. failure-prevention constraints;
9. 末尾重申：identity preservation (shortened form).

Always begin with:

`Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous [6/10/15]-second ...`

Always end with a shortened reaffirmation:

`Preserve the exact face, body proportions, clothing details and background from the first frame.`

Use English only inside the English prompt. Do not include counts, validation commentary, or alternatives inside it.

## Rhythm modes

### Groove 主导 vs Accent 主导

I2V 模型在同时处理"持续流动"和"锐利停顿"时容易产生模糊的中间状态。根据所选风格，明确 prompt 的侧重点：

| 主导策略 | 适用风格 | Prompt 策略 |
|---|---|---|
| **Groove 主导** | 弹性流行、克制流动、复古摇摆、松弛柔和、短视频律动、元气满满、俏皮活泼、韩系女团、日系轻快、甜美少女、柔和节奏、慵懒随性、自信时尚、冷艳气场 | 全文强调连续基底 groove，accent 描述为"groove 中的强调瞬间"而非"停顿"；使用 `while maintaining the groove` 结构 |
| **Accent 主导** | 沉稳锐利、力量感、电音律动、街头酷感 | 全文强调停顿-重启的对比，groove 描述为"停顿之间的弹性连接"；使用 `stops on the beat, then restarts` 结构 |

对 Groove 主导风格：
- 将 "one-beat sharp freeze" 改为 "a sharp accent within the continuous groove" 或 "a brief emphasis without stopping the flow"
- 将 "freeze" 改为 "elastic hold"（弹性流行）、"sustained peak"（克制流动）、"turn showcase"（复古摇摆）、"soft expansion"（松弛柔和）
- 在 prompt 中明确 `the groove never stops, accents are layered on top`

对 Accent 主导风格：
- 保留 "one-beat sharp freeze"（沉稳锐利）、"dime-stop"（电音）
- 确保 freeze 后紧跟 `rebounds immediately on the next beat`
- 在 prompt 中明确 `the contrast between hit and release is the core identity`

### 音乐同步

> **说明**：当前主流 I2V 模型（包括 Grok Imagine 1.5）**不生成真实音频**。以下"音乐同步"描述是**视觉节奏指令**——通过文字描述 beat 来引导模型生成有节奏感的视觉动作，而非实际的音画同步。如果平台支持音画同步生成，这些描述可能被模型用于音频生成参考；如果平台不支持，它们仅作为视觉节奏的文本引导。

Describe a style-matched, clear 4/4 beat within the archetype tempo range. Bind movement accents to the kick or snare. For sharp/heavy archetypes (沉稳锐利, 力量感, 电音), include one short musical break that matches the sharp freeze, then restart the feet, knee rebound, and opposing hand gesture together on the next beat. For flowing/swing/soft archetypes (克制流动, 复古摇摆, 松弛柔和), shape the music to match a sustained peak, turn showcase, or expansive moment instead — no break, no freeze.

For 短视频热舞, use a punchy 128–132 BPM dance-pop/K-pop challenge beat. Do not insert a musical break or full freeze. Bind 2–3 brief pose hits to the kick/snare and release each immediately back into the continuous groove.

### 仅动作

Do not request music or sound. Describe a steady implied 4/4 pulse and use phrases such as `on the strong beat`, `off-beat accent`, and `rebounds immediately on the next beat`. For sharp/heavy archetypes (沉稳锐利, 力量感, 电音) include `one-beat sharp freeze`; for flowing styles use `sustained peak hold`; for retro swing use `continuous swing roll`; for soft styles use `soft accent and release`.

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

## Generation Parameters

提示词本身不控制生成参数，但以下建议可显著影响舞蹈类 I2V 的输出质量。在每次回答的结尾，作为独立章节输出对应的参数建议。

### 通用参数

| 参数 | 建议范围 | 说明 |
|---|---|---|
| Motion / FPS | 2–4 | 太低则动作僵硬，太高则肢体变形；舞蹈类建议 3–4 |
| CFG / Guidance Scale | 5–8 | 6 是平衡点；动作密度高时降到 5–6 以降低变形风险；静态风格可到 7–8 |
| Steps | 20–30 | 25 是平衡点；复杂编排可用 30 |

### 风格参数微调

| 风格类型 | Motion | CFG | 说明 |
|---|---|---|---|
| 弹性流行 / 短视频律动 / 元气满满 / 俏皮活泼 | 3–4 | 5–6 | 高密度动作需要更高 motion、更低 CFG 防变形 |
| 沉稳锐利 / 力量感 / 电音律动 / 街头酷感 | 2–3 | 6–7 | 有定格需求，motion 不宜过高 |
| 克制流动 / 自信时尚 / 冷艳气场 | 2–3 | 6–7 | 流畅动作需要中等 motion |
| 复古摇摆 / 韩系女团 / 日系轻快 / 甜美少女 | 2–3 | 6–7 | 中等 |
| 松弛柔和 / 柔和节奏 / 慵懒随性 | 1–2 | 7–8 | 慢动作需要低 motion、高 CFG 保持清晰度 |
| 曲线展现 | 2–3 | 5–6 | 高风险风格，降低 CFG 防变形 |

### 其他建议

- 推荐使用 **固定 seed** 进行多次生成，便于对比和迭代
- 如果肢体变形严重，优先降低 Motion 而非 CFG
- 如果动作不够明显，优先提高 Motion 而非降低 CFG
- 初次生成建议用推荐范围的中间值，根据结果迭代调整

## Identity, physics, and safety

- Describe clothing bounce, flare, sway, sleeve lag, settling, and accessory inertia instead of anatomical emphasis.
- For a mirror-selfie first frame in 短视频热舞, do not force the phone to remain at face level. Let the dancer smoothly lower it out of the active dance area during the opening second so it no longer restricts two-hand choreography; prioritize dance flow while preventing phone duplication or reappearance.
- For normal styles, avoid `waistline`, `chest line`, `cleavage`, `sexy`, `hot`, `seductive`, `pure desire`, heavy arching, or anatomy-focused curves.
- For 曲线展现, use safe wording such as `graceful silhouette`, `natural S-shaped posture`, `soft curve created by weight shift`, `3/4 silhouette`, and `fabric following the movement`. Still avoid the high-risk terms above.
- Keep feet grounded during weight transfer. Avoid foot sliding, teleporting steps, instant direction changes, rigid whole-body rotation, frozen limbs between actions, identical arm loops, and extra or distorted limbs.
- Describe the background as stable and unchanged throughout the clip. If the source frame has clear structural elements (walls, doors, furniture), state `background remains stable and unchanged` in the prompt. Do not let background elements drift, warp, or shift with the dance motion.

## Negative Prompt

每个最终输出必须在同一个代码块内包含负向提示词（与正向 prompt 合并，用 `--- NEGATIVE ---` 分隔）。负向提示词分为三层，按所选的风格和首帧特征组合。

### 通用层（所有风格必加）

```
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background
```

### 风格层（按所选流派叠加）

**弹性流行 / 元气满满 / 俏皮活泼 / 甜美少女 / 韩系女团 / 日系轻快:**
```
stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

**沉稳锐利 / 力量感 / 街头酷感:**
```
light bouncy hops, cute gestures, flowing body rolls, soft holds, floating steps, weak hits, limp arms
```

**克制流动 / 自信时尚 / 冷艳气场 / 曲线展现:**
```
sharp snaps, stomps, dime-stop, rigid freeze, bouncy hops, cute gestures, abrupt direction changes, stiff posing, spine distortion
```

**复古摇摆:**
```
sharp freeze, stomps, dime-stop, rigid straight lines, mechanical hits, body rolls, stiff posing, straight-line rigidity
```

**松弛柔和 / 柔和节奏 / 慵懒随性:**
```
stomps, sharp hits, freeze, bouncy hops, fast switches, mechanical movement, rigid poses, angular shapes, explosive motion
```

**电音律动:**
```
flowing sweeps, soft sways, bouncy hops, body rolls, smooth transitions, cute gestures, loose movement, limp arms
```

**短视频热舞:**
```
turns, 3/4 angle, side travel, long freezes, camera motion, slow movement, body rolls, off-frame hands, same expression throughout, duplicate phone, phone at face level after first second, static face
```

### 服装层（按首帧服装特征叠加）

**长裙/阔腿裤:**
```
fabric collapse, fabric melting into legs, fabric merging with skin, stiff fabric, frozen hem, skirt disappearance
```

**高跟鞋:**
```
heel deformation, ankle twist, broken heel, foot sliding, heel separation
```

**宽松袖/长袖:**
```
sleeves merging with torso, frozen sleeves, sleeve disappearance, sleeve distortion
```

**配饰（项链/耳环/腰带等）:**
```
accessory disappearance, accessory morphing, accessory merging with body
```

### 组合规则

从通用层 + 风格层 + 服装层中选取所有匹配项，用逗号连接为一行。不要分行，不要加序号。最终负向提示词放在与正向 prompt 同一代码块中，用 `--- NEGATIVE ---` 分隔。

## Output format

After the user has selected the style, audio mode, and duration, answer in Chinese with:

1. a short confirmation of style, audio mode, duration, image adaptations, movement focus, and camera direction;
2. **英文提示词** — 一个代码块，包含：
   - `--- COMPACT ---` 精简版 prompt（55-85 词）
   - `--- FULL ---` 完整版 prompt（150-330 词）
   - `--- NEGATIVE ---` 负向提示词（通用层 + 风格层 + 服装层）
3. **中文提示词** as a complete natural translation in a code block;

   > **重要说明**：中文提示词是**审阅和编辑用的参考翻译**，帮助中文用户理解 prompt 的完整内容。**不建议直接用中文 prompt 生成视频**，原因如下：
   > - 当前主流 I2V 模型（Grok Imagine 1.5、Runway、Kling 等）对英文 prompt 的理解精度远高于中文
   > - 动作描述中的英文动作词汇（bounce、snap、glide、swing 等）在模型训练数据中对应更精确的视觉概念
   > - 中文 prompt 可以用于中文优先的模型（如可灵），但此时需要调整词汇风格以匹配该模型的理解范式

4. a short explanation of the dynamic contour, groove character, beat hits, the archetype's climax form (freeze-restart, body-roll peak, turn showcase, micro-hits, etc.), weight transfer, signature grammar choices, and safety adaptations; for 短视频热舞 also briefly note the early hook and loop-friendly ending;
5. one concrete next adjustment, such as stronger footwork, denser hand gestures, a sharper pause, or another style;
6. **生成参数建议** — 按 `## Generation Parameters` 章节输出 Motion、CFG、Steps 建议；
7. if the requested choreography is highly precise (exact teaching sequence, complex isolations that must be accurate, or multi-person formation that cannot tolerate error), add a brief note that pure text I2V has inherent limits and a motion-reference / performance-capture workflow would be more reliable when available.

The English version is the recommended generation prompt. The Chinese version is for review and editing.

## Iteration Guide

如果生成的视频出现以下问题，调整策略如下：

### 肢体变形 / 多出一只手 / 腿弯曲异常
1. 检查 Motion 参数是否过高，降低到 2
2. 在 negative prompt 中增加 `extra limbs, mutated hands, bad anatomy`
3. 减少 prompt 中的复杂肢体交叉动作（如交叉步、大幅度转身）
4. 增加肢体对称性描述

### 动作不明显 / 几乎不动
1. 提高 Motion 参数到 4
2. 降低 CFG 到 5–6
3. 在 prompt 中增加更具体的方向性动词（left/right/forward/backward）
4. 检查是否过度使用了 "subtle" "gentle" 等弱化词汇

### 脚滑动 / 地面不稳
1. 在 negative prompt 中增加 `foot sliding, floating feet, teleporting steps`
2. 在 prompt 中增加 `grounded weight transfer, each step plants firmly`
3. 减少 prompt 中的快速方向切换

### 面部变形 / 身份丢失
1. 确保 identity preservation 在 prompt 第 1-2 句
2. 降低 Motion 到 2
3. 提高 CFG 到 7–8
4. 在 negative prompt 中增加 `face morphing, face deformation, different face`

### 定格时间过长 / 像卡住
1. 确保 freeze 描述中有明确的 `rebounds immediately on the next beat`
2. 将 freeze 时长从 `one-beat` 改为 `half-beat` 或 `brief`
3. 对于非沉稳锐利/电音风格，全部改为 Groove 主导策略

### 服装与身体粘连
1. 在 negative prompt 中增加 `fabric melting into skin, fabric collapse, stiff fabric`
2. 在 prompt 中增加 `fabric trails behind, flares and settles naturally`
3. 降低 CFG 到 5–6

### 反复出现一模一样的动作段
1. 在 prompt 中用具体位置变化打破循环（left→right→forward→back-left）
2. 在 negative prompt 中增加 `exact loops, identical repeating motions`
3. 确保 motif reprise 描述中有明确的变化（高度/方向/力度/速度）

### 背景漂移或变形
1. 在 negative prompt 中增加 `background warping, background shifting, background morphing`
2. 在 prompt 中增加 `background remains stable and unchanged`
3. 降低 Motion 到 2

## Anti-patterns

- Generating without a first frame.
- Generating before style selection.
- Omitting audio-mode selection or silently choosing motion-only.
- Ignoring an explicit 6s/10s/15s request, or failing to default to 15s when duration is omitted.
- Mixing timestamps, phrase structure/density profiles, or word ranges from different duration profiles.
- Writing lower-body and upper-body actions as two unrelated inventories.
- Diluting action density below the archetype's structure profile — each phrase needs enough movement to serve its structural role.
- Filling the selected duration with random actions that lack a base groove.
- Demanding constant change with no preparation, follow-through, or recovery.
- Treating all repetition as failure; a varied motif return is valid choreography.
- Freezing between movements except at the planned beat accent.
- Forcing a full freeze, half-turn, camera motion, static expression, or face-level phone hold into 短视频热舞.
- Using complex camera motion to compensate for weak choreography.
- Applying the same four-phase structure to every style regardless of archetype.
- Stacking disconnected poses without transitions, weight transfers, or connective tissue.
- Using generic "changes into" for every transition instead of style-specific connection vocabulary.
- Forcing a sharp freeze into inherently flowing styles (克制流动, 复古摇摆, 松弛柔和, 柔和节奏).
- Using half-turn as the default feature move for every style.
- Uniform action density across all phrases with no build, peak, or release.
- Reusing the same 3–4 movement patterns for every style with only different adjectives.
- Expecting the model to execute precise second-level timestamps — time markers are only for choreographic sequencing, not frame-accurate timing.
- Omitting the negative prompt — negative prompts are a critical component of I2V quality.
- Writing the identity preservation only at the end — it must appear at both the beginning (position 1-2) and the end of the prompt.
- Implying the model generates real audio in music-sync mode — music descriptions are visual rhythm cues only.
- Using meta-descriptions in the final prompt (e.g., "because the feet are cropped") — describe only visible actions, not the reasoning behind them.
