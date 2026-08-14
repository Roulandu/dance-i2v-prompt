# High-Density Prompt Examples

Use these examples only after analyzing the actual first frame and reading `choreography-engine.md`. Adapt footwear, clothing, free space, gesture visibility, expression, and camera to the source image. Do not copy a feature move that the first frame cannot support.

## Contents

1. [Duration quick reference](#duration-quick-reference)
2. [弹性流行：动感节奏（音乐同步·6秒）](#弹性流行动感节奏音乐同步6秒)
3. [弹性流行：动感节奏（音乐同步·10秒）](#弹性流行动感节奏音乐同步10秒)
4. [弹性流行：动感节奏（音乐同步·15秒）](#弹性流行动感节奏音乐同步15秒)
5. [沉稳锐利：街头酷感（仅动作·15秒）](#沉稳锐利街头酷感仅动作15秒)
6. [克制流动：自信时尚（音乐同步·15秒，高跟鞋）](#克制流动自信时尚音乐同步15秒高跟鞋)
7. [复古摇摆：复古摇摆（音乐同步·15秒）](#复古摇摆复古摇摆音乐同步15秒)
8. [松弛柔和：柔和节奏（仅动作·15秒）](#松弛柔和柔和节奏仅动作15秒)
9. [电音：电音律动（音乐同步·10秒）](#电音电音律动音乐同步10秒)
10. [短视频律动：短视频热舞（音乐同步·15秒）](#短视频律动短视频热舞音乐同步15秒)
11. [弹性流行：韩系女团（音乐同步·10秒）](#弹性流行韩系女团音乐同步10秒)
12. [精简版 vs 完整版对比示例](#精简版-vs-完整版对比示例)
13. [首帧裁切适配片段](#首帧裁切适配片段)
14. [音频模式替换片段](#音频模式替换片段)
15. [Lessons encoded by these examples](#lessons-encoded-by-these-examples)

## Duration quick reference

Never borrow timestamps, phrase structures, or word ranges from another row. Timestamps are internal choreographic planning markers only — the final prompt uses narrative sequencing.

| Duration | Required phrases | Structural beats | Compact words | Full words |
|---|---|---|---|---:|---:|
| 6s | `0–2s`, `2–4s`, `4–6s` | 1 peak beat + 1 motif reprise | 55–75 | 150–220 |
| 10s | `0–3s`, `3–6s`, `6–8s`, `8–10s` | 2 structural beats (build + payoff) | 60–80 | 190–270 |
| 15s | `0–4s`, `4–8s`, `8–12s`, `12–15s` | 2–3 structural beats + layered variation | 65–85 | 230–330 |

## 弹性流行：动感节奏（音乐同步·6秒）

适合：全身清晰、平底鞋或运动鞋、空间充足的首帧。短片紧凑可读：一个建立、一个加速、一个末段冲刺峰值，以弹性收束代替定格。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 6-second bouncy dance. Generate a bright 4/4 pop beat at 112–124 BPM; accents land on the kick and snare. Maintain a springy knee bounce and grounded weight exchange. She opens with two lively side steps and open palms, springs into a point-and-retract on the first strong beat. Then she bounces into layered step-touches with shoulder accents, changes body angle on a weight shift, and switches hand levels on the off-beat. In the final moments, hands rebound through overhead reaches, reprise the opening palm motif higher, land both arms high on the final accent, hold a half-beat elastic hold, and settle bouncily. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 6-second bouncy dance in one take. Generate a bright 4/4 pop beat at 112–124 BPM; accents land on the kick and snare.

Maintain a springy bent-knee bounce and grounded weight exchange. Energy builds light, ramps steadily to a final-phrase peak, then settles with a bouncy release.

She opens with two lively side steps with both palms opening, springs the leading hand into a point-and-retract, and lands them together on the first strong beat. Then she bounces into a layered step-touch with quick shoulder bounces, changes body angle on a light weight shift, and rebounds into a fast two-hand level switch on the off-beat. In the final moments, the hands rebound through overhead reaches and cross-body changes, she reprises the opening palm motif higher, lands both arms high on the final accent, holds a half-beat elastic hold, and settles bouncily.

Vary low and high hand levels, peaking high. Weight transfers stay grounded with soft-knee recovery; clothing bounces and settles. Expression is confident and lively. Keep the camera a stable wide front-facing shot with micro drift. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid foot sliding, dead gaps, exact loops, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

## 弹性流行：动感节奏（音乐同步·10秒）

适合：与 6 秒示例相同的首帧条件，用更完整的移动、反拍和加速展开，末段进入冲刺峰值。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 10-second bouncy energetic dance. Generate a bright 4/4 pop-dance beat around 112–124 BPM; accents land on the kick and snare. Maintain a springy knee bounce and grounded weight exchange. She opens with side steps and open palms, springs into a point-and-retract on the first strong beat. Then she bounces into layered step-touches with shoulder accents, changes body angle, and switches hand levels on the off-beat. The density ramps as she accelerates through overhead reaches and cross-body swings, pulls a quick direction switch. In the final moments, she sprints into the peak with accelerated open-palm gestures, reprises the opening motif higher, lands both arms high through the final accent, holds a bright half-beat elastic hold, and settles bouncily. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 10-second bouncy energetic dance in one take. Generate a bright 4/4 pop-dance beat around 112–124 BPM; accents land on the kick and snare.

Maintain a springy bent-knee bounce and grounded weight exchange. The energy builds light, ramps through the middle, peaks in the final phrase, then settles with a bouncy release.

She opens with two lively side steps with both palms opening, springs the leading hand into a point-and-retract, and lands the planted step-touch and compact point together on the first strong beat. Then she bounces into a layered step-touch with quick shoulder bounces, changes body angle on a light weight shift, and rebounds through alternating high-low hand levels with a fast two-hand switch on the off-beat. The density ramps: she accelerates into quick step-touch changes, springs through overhead reaches and cross-body swings, and pulls one quick direction switch with the hands bounding high. In the final moments, she sprints into the peak — accelerating open-palm gestures at alternating levels, a bright overhead reach, then a reprise of the opening palm motif at a new height — lands both arms high through the final accent, holds a bright half-beat elastic hold, and settles bouncily through both feet.

Vary hand levels from mid to high, peaking high in the last phrase. Weight transfers through planted feet with soft-knee recovery; clothing bounces and settles. Expression is confident and lively. Use a stable wide front-facing camera with slight drift. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid foot sliding, dead gaps, exact loops, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

## 弹性流行：动感节奏（音乐同步·15秒）

适合：需要完整三段递进（建立→旅行爬升→末段冲刺）的长版，频率最高的爆发放在最后一句。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second bouncy energetic dance. Generate a bright 4/4 pop-dance beat around 112–124 BPM; accents land on the kick and snare. Maintain a springy knee bounce and grounded weight exchange. She opens with side steps and open palms, springs into a point-and-retract on the first strong beat. Then she bounces into sideways travel as arms open and close, adds layered step-touches with shoulder bounces, and switches hand levels on the off-beat. The ramp builds as she accelerates through overhead reaches and cross-body swings, pulls a quick direction switch. In the final moments, she sprints into the peak with accelerated open-palm gestures, reprises the opening palm motif at a new height, lands both arms high through the final accent, holds a bright half-beat elastic hold, and settles bouncily. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second bouncy energetic dance in one take. Generate a bright 4/4 pop-dance beat around 112–124 BPM; accents land on the kick and snare.

Maintain a springy bent-knee bounce and grounded weight exchange between every named move. The energy builds light, ramps steadily through the middle, peaks in the final phrase with a bright sprint finish, then settles with a bouncy release.

She opens with two simple side steps with both palms opening, springs the leading hand into a point-and-retract, and lands the planted step-touch and compact point together on the first strong beat to introduce the palm motif. Then she bounces into sideways travel as the arms open and close, rebounds through a layered step-touch with quick shoulder bounces, and changes body angle on a light weight shift with a fast two-hand level switch on the off-beat. The ramp builds: she accelerates into quick step-touch changes, springs through alternating overhead reaches and cross-body swings, and pulls a quick direction switch with the hands bounding high and low. In the final moments, she sprints into the peak — accelerating open-palm gestures at alternating levels, a bright overhead reach, then a reprise of the opening palm motif at a new height — lands both arms high through the final accent, holds a bright half-beat elastic hold, and settles bouncily through both feet.

Vary hand levels from mid to high, peaking high in the last phrase. Weight transfers through planted feet with soft-knee recovery; clothing bounces, trails, and settles. Expression is confident and lively. Use a stable wide front-facing camera with slight drift. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid foot sliding, dead gaps, exact loops, frantic switching, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

## 沉稳锐利：街头酷感（仅动作·15秒）

适合：城市、运动或宽松穿搭、需要明显重量感但不生成音乐的首帧。Accent 主导策略：仅动作模式保留一拍锐利定格作为中段高潮，随即在下一拍通过脚、膝与对侧手势反弹重启。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second grounded street-style dance. Do not add music or sound; organize the performance around a steady implied 4/4 pulse with strong-beat hits, one off-beat accent, and one one-beat sharp freeze with an immediate next-beat rebound. Keep a low, grounded knee pulse and side-to-side weight transfer. She opens with firm side steps and forearm cuts, plants into a stomp-rebound with open hands on the first strong beat. Then she travels through a cross-behind step with rising fists, rocks forward and back with diagonal arm cuts, and drives into a 3/4 angle with elbow accents. She loads the supporting leg, pushes into a step-turn-step, strikes the one-beat sharp freeze with one fist high and one low — the climax — then rebounds as the knees restart and hand levels reverse. In the final moments, she adds a weighted diagonal step, reprises the opening stomp-rebound, and finishes with a side hit and heavy settle. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second grounded street-style dance in one take. Do not add music or sound; organize the performance around a steady implied 4/4 pulse with strong-beat hits, one off-beat accent, and one one-beat sharp freeze with an immediate next-beat rebound through the feet, knees, and opposing hand gesture.

Keep a low, grounded knee pulse and believable side-to-side weight transfer alive between actions. The performance alternates grounded build with heavy impact, holds tension into a mid-climax freeze, then lands a second weighted hit before a solid settle.

She opens with firm steps left then right while a sharp forearm cut loads into a side point, plants into a stomp-rebound as both hands open, and lands the planted foot and shoulder hit together on the first strong beat. Then she travels through a cross-behind step while one fist rises near the shoulder, rocks forward and back as the opposite arm cuts diagonally, and drives into a 3/4 body angle with two compact elbow accents and a quick off-beat head turn. She loads the supporting leg, pushes through the planted foot into a grounded step-turn-step, lands through soft knees, and strikes the one-beat sharp freeze with one fist high and one low — the climax — then on the next beat the knees rebound, the feet step out, and the hand levels reverse together. In the final moments, she adds a weighted diagonal step and quick direction switch, reprises the opening stomp-rebound on the opposite side with a strong open palm, and finishes with a side hit, a half-beat hold, and a heavy grounded settle.

Keep the base low and rise into mid-level hits, with sharp angle changes that face the camera intentionally. The torso prepares before every direction change, shoulders counter the hips, and fabric lags before settling. Expression is focused and cool. Use a stable wide front-facing camera with micro side tracking. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid sliding feet, rigid rotation, dead gaps, identical loops, camera bounce, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, light bouncy hops, cute gestures, flowing body rolls, soft holds, floating steps, weak hits, limp arms
```

## 克制流动：自信时尚（音乐同步·15秒，高跟鞋）

适合：高跟鞋、紧身裙或需要更稳定下盘但仍保持高动作密度的首帧。Groove 主导策略：全程无定格，中段用持续的上肩到髋波浪峰值，结尾是流动的收束。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second confident fashion dance. Generate a polished 4/4 fashion-pop beat around 114–124 BPM; accents land on the kick and snare, and the music shapes a sustained flowing peak rather than any break. Maintain a smooth active knee rebound with continuous dynamic weight transfer. She opens with controlled side steps and long arm lines, glides into a heel-stable step-touch with wrist rotations, and lands a clean hip-and-palm accent on the first strong beat. Then she flows through a cross-behind step with hip drive, glides forward and back with a soft shoulder-to-hip wave, and drifts to a 3/4 angle with an asymmetric line. She pivots into a continuous shoulder-to-hip wave as long asymmetric lines open, releases into a soft held shape. In the final moments, she reprises the opening long-line motif with changed hand levels, glides through direction changes, closes into a final precise palm accent, and settles evenly. Use one slow front-to-3/4 arc in a stable wide full-body shot. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second confident fashion dance in one take. Generate a polished 4/4 fashion-pop beat around 114–124 BPM; accents land on the kick and snare, and the music shapes a sustained flowing peak rather than any break.

Maintain a smooth active knee rebound with continuous dynamic weight transfer and pronounced hip drive. The movement rises through continuous flow, swells into a mid body-wave peak, then releases into a soft flowing finish.

She opens with two controlled side steps while one arm extends into a long line and the other holds a precise open hand, glides into a heel-stable step-touch as the wrists rotate to finish the lines, then lands a clean hip-and-palm accent on the first strong beat. Then a deliberate cross-behind step keeps the hips driving as one hand draws inward and the other sweeps outward, weight glides forward and back with a soft shoulder-to-hip wave, and she drifts to a slight 3/4 angle with an asymmetric high-low line and a calm head turn on the off-beat. She loads the supporting foot, pivots on the planted foot into a continuous shoulder-to-hip wave as long asymmetric lines open, and releases the peak into a soft held shape with clear weight on the secure heel — clear weight transfer keeps the heels stable. In the final moments, she reprises the opening long-line motif with changed hand levels, glides through two short direction changes, closes into a final precise palm accent, holds with flow still running through the wrists, and settles evenly.

Raise from mid to high through the flowing peak, then descend for the finish; the 3/4 angle shows the long line. Skirt and sleeves trail behind the lines, then settle. Expression is confident and focused. Use one slow front-to-3/4 arc in a stable wide full-body shot. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid fast shuffles, wide slides, repeated hops, sharp snaps, stiff halts, dead gaps, identical loops, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, sharp snaps, stomps, dime-stop, rigid freeze, bouncy hops, cute gestures, abrupt direction changes, stiff posing, spine distortion, heel deformation, ankle twist, broken heel, foot sliding, heel separation
```

## 复古摇摆：复古摇摆（音乐同步·15秒）

适合：复古服装、年代感场景或希望肩髋对答明显、摇摆从头到尾不停的首帧。Groove 主导策略：中段是三点转身展示并带布料甩动，无定格，结尾落回开场摇摆。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second retro swing dance. Generate a crisp 4/4 retro-pop groove around 108–116 BPM with a clear backbeat; the strongest accents land on the beat, and the music carries a buoyant continuous swing with a turn-showcase swell in the middle. Keep a buoyant side-to-side swing with shoulder-hip counter-rhythm alive through every move. She opens with swing steps and forearm rolls, swings into a heel-toe twist with a finger-snap gesture, and lands a shoulder-and-foot accent on the first strong beat. Then she rolls into a three-step turn with both arms waving, the skirt flares through the turn while the shoulder-hip rhythm stays alive. The swing returns front-facing as she adds alternating shoulder rolls and rocks forward and back into a finger-snap accent. In the final moments, she reprises the opening twist motif in reverse with higher arm waves, lands a buoyant shoulder-foot hit, and holds the pose with the hips still swinging into a relaxed finish. Use a stable wide front-facing camera with subtle side tracking. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second retro swing dance in one take. Generate a crisp 4/4 retro-pop groove around 108–116 BPM with a clear backbeat; the strongest shoulder, hand, and foot accents land on the beat, and the music carries a buoyant continuous swing with a turn-showcase swell in the middle — no break, no freeze.

Keep a buoyant side-to-side swing with shoulder-hip counter-rhythm alive through every move; the swing never stops. A buoyant side-to-side swing carries the whole clip, intensifies through a middle turn showcase, then returns to the opening swing for a relaxed finish.

She opens by rocking left and right through two swing steps while both forearms roll outward, swings into a heel-toe twist as one hand makes a playful finger-snap gesture and the other opens, and lands a shoulder-and-foot accent together on the first strong beat. Then she rolls into a three-step turn with both arms waving from shoulder to fingertips, the skirt flares through the turn while the shoulder-hip rhythm stays alive, and the feet carry the swing back to the front on the off-beat. The swing returns front-facing as she twists into a heel-toe variation, adds alternating shoulder rolls with palms drawing small circles, and rocks forward and back into a finger-snap accent. In the final moments, she reprises the opening twist motif in reverse with higher arm waves and quicker finger gestures, lands a buoyant shoulder-foot hit, and holds the pose with the hips still swinging into a relaxed finish.

Keep the floor path circular and side-to-side, rising high through the turnaround. Fabric sways, flares during the turn, and settles with believable lag. Expression is relaxed and cheerful. Use a stable wide front-facing camera with subtle side tracking. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid rigid spinning, sliding feet, dead gaps, exact loops, camera shake, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, sharp freeze, stomps, dime-stop, rigid straight lines, mechanical hits, body rolls, stiff posing, straight-line rigidity
```

## 松弛柔和：柔和节奏（仅动作·15秒）

适合：明确要求柔和气质但仍希望动作丰富、连续且像真实舞蹈的首帧。Groove 主导策略：只用柔和词汇，无硬切、无重拍冲击、无定格，峰值是展开的软性持留。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second soft rhythmic dance. Do not add music or sound; organize the choreography around a steady implied 4/4 pulse with gentle strong-beat breaths, one off-beat hand variation, and a soft accent and release. Keep a relaxed continuous sway with a soft knee pulse. She opens with compact side steps and open palms, glides into a toe-point step-touch with a rising soft arc, and settles the foot placement with an open-palm accent on the first strong beat. Then she drifts through a gentle cross-behind step with an arm wave, sways forward and back with hand level exchanges, and gradually turns to a slight angle with a shoulder roll. An expansive moment opens with a wide flowing arm sweep and gentle body-angle change, then a soft sustained hold as fabric flows and settles. In the final moments, she reprises the opening sway motif in softer form with a high-to-low sweep, lands the final open-palm accent, and settles evenly into a quiet landing. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second soft rhythmic dance in one take. Do not add music or sound; organize the choreography around a steady implied 4/4 pulse with gentle strong-beat breaths, one off-beat hand variation, and a soft accent and release rather than any freeze.

Keep a relaxed continuous sway with a soft knee pulse so softness never becomes static posing. The piece floats low for a slow start, rises gently through small swells into an expansive middle, then softens into a quiet landing.

She opens by swaying through two compact side steps while both palms open and one wrist turns outward, glides into a toe-point step-touch as the opposite hand rises in a soft arc, then settles the foot placement with an open-palm accent on the first strong beat. Then she drifts through a gentle cross-behind step while one arm waves from shoulder to fingertips, swaying forward and back as the hands exchange high and low positions, and gradually turns to a slight angle with a small shoulder roll and a soft head tilt on the off-beat. An expansive moment opens: a wide flowing arm sweep with a gentle body-angle change, then a soft sustained hold as the breathing continues and the fabric flows and settles. In the final moments, she reprises the opening sway motif in softer form with a high-to-low sweep, lands the final open-palm accent, holds briefly, and settles evenly into a quiet landing.

Move from low to a wide mid-high expansion during the peak, then sink back down. Expression is calm and engaged. Clothing flows behind the movement and keeps settling. Use a stable wide front-facing camera with slight drift. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid foot sliding, limp arms, abrupt pauses, identical loops, exaggerated slow motion, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stomps, sharp hits, freeze, bouncy hops, fast switches, mechanical movement, rigid poses, angular shapes, explosive motion
```

## 电音：电音律动（音乐同步·10秒）

适合：机能风、夜景、锐利造型。Accent 主导策略：音乐同步模式，中段是 dime-stop 机械定格高潮——这是电音的灵魂，可保留一拍定格并紧接下一拍爆发重启。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 10-second electronic popping dance. Generate a tight 4/4 electronic beat near 122–128 BPM; one short break matches a one-beat mechanical dime-stop, then feet, knees, and the opposing hand restart together. Maintain a compact knee pulse between accents. She opens with compact fast step-touches and forearm cuts, snaps into a heel-toe twist with hand level switches, and locks one arm while planting the foot on the first strong beat. Then she switches point-and-retract gestures with angular shoulder shapes, cuts body angle on a weight shift, and layers rapid shoulder hits over a forward-back change on the off-beat. She loads one foot, delivers a full mechanical hit, snaps to a one-beat dime-stop freeze — the climax — then the knees rebound, feet step apart, and both hands reverse in an explosive restart. In the final moments, she accelerates rapid hand cuts over a compact direction switch, reprises the opening motif at a changed arm level, lands a final locked-arm hit, and settles with residual tension. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 10-second electronic popping dance in one take. Generate a tight 4/4 electronic beat near 122–128 BPM; one short break matches a one-beat mechanical dime-stop, then feet, knees, and the opposing hand restart together.

Maintain a compact knee pulse between accents. The pulse stays tight, hits a mid dime-stop climax, then explodes into a fast finish.

She opens with compact fast step-touches as the forearms cut left and right, snaps into a heel-toe twist as the hands switch levels, and locks one arm while planting the foot on the first strong beat. Then she switches point-and-retract gestures while the body isolates into angular shoulder shapes, cuts body angle on a weight shift, and layers two rapid shoulder hits over a forward-back change on the off-beat. She loads one foot, delivers a full mechanical hit, snaps to a one-beat dime-stop freeze — the climax — then the knees rebound, feet step apart, and both hands reverse in an explosive restart. In the final moments, she accelerates rapid hand cuts over a compact direction switch, reprises the opening step-touch motif at a changed arm level, lands a final locked-arm hit, holds half a beat, and settles with residual tension.

Drop low between hits, locking mid shapes on the accents. Repeated hits show visible release; clothing reacts sharply, then settles. Expression is focused and intense. Use a stable wide front-facing camera with micro tracking only. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid foot sliding, teleporting steps, dead gaps, exact loops, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, flowing sweeps, soft sways, bouncy hops, body rolls, smooth transitions, cute gestures, loose movement, limp arms
```

## 短视频律动：短视频热舞（音乐同步·15秒）

适合：竖屏全身镜面自拍（或直接面对镜头）、需要 128–132 BPM 挑战感、强开头钩子和循环友好结尾的首帧。Groove 主导策略：机位完全锁定，只有不到半拍的微击，没有任何定格。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 15-second front-facing short-form dance challenge. Generate a punchy 128–132 BPM 4/4 dance-pop challenge beat; bind three pose hits to the kick and snare, each shorter than half a beat, and never use a full freeze. Keep soft knee bounces, side-to-side hip groove, and responsive shoulders pulsing through every hand pose. She opens from a narrow stance into a wide frontal rebound and delivers an explosive camera-directed point as the first micro-hit, flicks it into an open palm while the knees keep pulsing. Then she sustains the wide-stance groove with wrist flicks and cheek-level gestures, snaps into alternating cross-steps and a compact knee lift with shoulder-level fists for the second micro-hit. She gathers into fast feet-together elastic rebounds, raises one arm overhead into a centered two-hand shape, and alternates bright smiles and confident looks while a third micro-hit fires off the snare. In the final moments, she accelerates hand changes, reprises the opening open-palm motif at a new height, lands the final brief accent, and holds a loop-friendly pose close to the opening silhouette. Use a completely locked wide front-facing camera. Preserve the exact face, proportions, outfit, mirror geometry, lighting, and room.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 15-second front-facing short-form dance challenge in one take. Generate a punchy 128–132 BPM 4/4 dance-pop challenge beat; bind three pose hits to the kick and snare, each shorter than half a beat, and never use a full freeze.

Keep soft knee bounces, side-to-side hip groove, and responsive shoulders pulsing through every hand pose. High energy from the first beat, a strong hook up front, dense micro-hits through the middle, and a return to the opening energy for a seamless loop.

She opens from a narrow stance into a wide frontal rebound and delivers an explosive camera-directed point as the first micro-hit, flicks it into an open palm while the knees keep pulsing, and establishes the challenge groove. Then she sustains the wide-stance groove as the hands switch through a wrist flick and cheek-level gesture, then snaps into alternating cross-steps and a compact knee lift with small shoulder-level fists for the second micro-hit. She gathers into fast feet-together elastic rebounds, raises one arm overhead into a centered two-hand shape, and alternates bright smiles, a playful open-mouth lyric reaction, and a confident look with direct eye contact while a third micro-hit fires off the snare. In the final moments, she accelerates the hand changes over a reverse step-touch, reprises the opening open-palm motif at a new height, lands the final brief accent, and holds a loop-friendly pose close in energy and silhouette to the opening stance so the clip can restart seamlessly.

Stay strictly front-facing with mid-level hands and high and low accents, never traveling. Hair and skirt follow the hip rhythm with natural lag. Use a completely locked wide mirror-view camera with the full body and heels visible. Preserve the exact face, proportions, outfit, mirror geometry, lighting and room. Avoid turns, side travel, long freezes, foot sliding, static expression, camera motion, exact loops, duplicate phones or reflections, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, turns, 3/4 angle, side travel, long freezes, camera motion, slow movement, body rolls, off-frame hands, same expression throughout, duplicate phone, phone at face level after first second, static face
```

## 弹性流行：韩系女团（音乐同步·10秒）

适合：干净舞台感或摄影棚首帧，需要手位精确、表情管理。Groove 主导策略：中段展示精准 point choreography，末段是干净收束而非全定格。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 10-second polished K-pop dance. Generate a bright 4/4 dance-pop beat around 120–126 BPM; clean accents land on the kick and snare, and the music shapes a precise middle showcase. Maintain a light but continuous knee bounce and exact weight exchange. She opens with clean step-touches and exact chest-level point positions, switches one hand to an open palm and the other to a compact frame, and lands the foot and point on the first strong beat. Then she adds a cross-step and direction switch while the arms deliver clean point choreography with asymmetric high-low lines and a camera-aware head turn on the off-beat. She loads the supporting foot into the showcase with a body-angle pivot and precise point levels, one arm extending as the other retracts into a high-low frame. In the final moments, she reprises the opening point motif at a higher level over a reverse step-touch, lands a crisp half-beat hold without any full freeze, and settles cleanly. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing details, and background, create a continuous 10-second polished K-pop dance in one take. Generate a bright 4/4 dance-pop beat around 120–126 BPM; clean accents land on the kick and snare, and the music shapes a precise middle showcase rather than any break.

Maintain a light but continuous knee bounce and exact weight exchange. The performance stays clean and steady, opens into a point-choreography showcase mid-clip, then finishes crisp and camera-aware.

She opens with clean step-touches with both hands in exact chest-level point positions, switches one hand to an open palm and the other to a compact frame, and lands the foot and point together on the first strong beat. Then she adds a cross-step and direction switch while the arms deliver clean point choreography — a sharp mid-open into asymmetric high-low lines — layered with a quick shoulder accent and a camera-aware head turn on the off-beat. She loads the supporting foot into the showcase: a body-angle pivot with the hands slicing through exact point levels, one arm extending as the other retracts into a precise high-low frame with a confident point. In the final moments, she reprises the opening point motif at a slightly higher level over a reverse step-touch, switches the final accents between each precise hand level, and lands a crisp half-beat hold without any full freeze, then settles cleanly.

Move from chest-level to the high point line for the showcase, returning mid for the finish. Hands stay precise; clothing moves in clean lines. Expression is confident and camera-aware with controlled smiles. Use a stable wide front-facing camera with slight drift. Preserve the exact face, body proportions, clothing details and background from the first frame. Avoid loose timing, foot sliding, exaggerated body rolls, exact loops, or distorted limbs.
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

## 精简版 vs 完整版对比示例

以 6 秒弹性流行为例，展示同一 prompt 的精简版和完整版差异。精简版（约 70 词）将核心指令压缩到有效 attention 窗口内，完整版（约 170 词）保留全部编排细节。

```text
--- COMPACT ---
Using the provided image as the exact first frame, preserving the exact face, body proportions, clothing, and background, create a continuous 6-second bouncy dance. Generate a bright 4/4 pop beat at 112–124 BPM; accents land on the kick and snare. Maintain a springy knee bounce and grounded weight exchange. She opens with side steps and open palms, springs into a point-and-retract on the first strong beat. Then she bounces into layered step-touches with shoulder accents, changes body angle on a weight shift, and switches hand levels on the off-beat. In the final moments, hands rebound through overhead reaches, reprise the opening palm motif higher, land both arms high on the final accent, hold a half-beat elastic hold, and settle bouncily. Use a stable wide front-facing camera. Preserve the exact face, body proportions, clothing, and background.
--- FULL ---
[Full version with 150-220 words — see the actual 6s example above for the complete text]
--- NEGATIVE ---
distorted limbs, extra fingers, extra limbs, mutated hands, poorly drawn hands, poorly drawn face, bad anatomy, fused fingers, too many fingers, long neck, disfigured, ugly, deformed, blurry, low quality, watermark, text, signature, clone, duplicate, double body, foot sliding, floating feet, teleporting steps, rigid body rotation, frozen limbs, identical repeating motions, dead gaps, camera shake, whip pan, fast orbit, extreme close-up, body part out of frame, background warping, background shifting, background morphing, unstable background, stiff posing, heavy stomps, slow motion, body rolls, dime-stop, rigid freeze, robotic, limp arms
```

## 首帧裁切适配片段

When feet are cropped, replace unsafe lower-body and camera claims with (no meta-descriptions — describe only visible actions):

```text
Keep the choreography compact and grounded: use visible knee rhythm, small planted weight shifts, controlled body-angle changes, and dense shoulder, arm, hand, and head variations. Preserve the widest stable composition compatible with the exact first frame; do not abruptly zoom out or invent a sudden full-body reframe.
```

When hands begin occluded, use:

```text
Begin with shoulder bounces, elbow changes, and broad arm paths that move the hands into a clearly visible area, then introduce the detailed hand shapes. Keep the upper-body action at the archetype's planned density without requiring hidden fingers to appear instantly.
```

## 音频模式替换片段

Use only one of the following blocks.

### 音乐同步

> 注意：以下描述是视觉节奏指令，不是实际音频生成。I2V 模型不生成真实音频，beat 描述仅用于引导视觉节奏。

```text
Generate a clear, style-matched 4/4 dance beat around [tempo range]. Movement accents land on the kick and snare. For sharp/heavy archetypes (沉稳锐利, 力量感, 电音): a short musical break matches the one-beat sharp freeze, then on the next beat the feet restart, knees rebound, and the opposing hand gesture fires together. For flowing/swing/soft archetypes (克制流动, 复古摇摆, 松弛柔和): the music shapes a sustained peak, turn showcase, or expansive moment instead — no break, no freeze. For 短视频热舞: no musical break — bind 2–3 brief pose hits to the kick/snare, each released immediately back into the groove.
```

### 仅动作

```text
Do not add music or sound. Organize the movement around a steady implied 4/4 pulse with strong-beat hits and one off-beat accent. For sharp/heavy archetypes, include one one-beat sharp freeze with an immediate next-beat rebound through the feet, knees, and opposing hand gesture. For flowing styles, use a sustained peak hold; for swing, a continuous swing roll; for soft styles, a soft accent and release. For 短视频热舞, use brief hit-and-release accents lasting less than half a beat with the knee/hip pulse continuing through every pose.
```

## Lessons encoded by these examples

- Different archetypes have different rhythm structures; a universal template produces stiffness. Match the structure to the archetype.
- Dynamic contour (the clip's overall energy shape) gives the dance build, peak, and release instead of uniform mechanical pacing.
- Signature move sequences plus style-specific connection words make a style recognizable — not just swapped adjectives.
- A one-beat freeze is a climax for sharp/heavy archetypes only; bouncy, flowing, and swing styles replace it with elastic holds, sustained peaks, and turn showcases.
- Connection words carry style identity — "changes into" is a last resort.
- High-risk movements (half-turn, jump, X-arms, direct forward points) have safe substitutions that protect visual quality.
- Spatial design — vertical levels, floor patterns, body angles — adds richness without adding action counts.
- A planned motif reprise creates structure; an identical loop creates visible repetition.
- Continuous groove and grounded recovery prevent the empty gaps that make dense choreography look mechanical.
- Short-form challenges need continuous groove, sub-half-beat micro-hits, an early hook, and a loop-friendly ending.
- Mirror-selfie dance can lower the phone to free both hands and keep facial performance lively.
- Stable camera work protects foot placement and limb consistency during dense choreography.
- Clothing, hair, and accessories continue settling during a sharp pose, preserving physical life.
- High heels or cropped limbs change movement risk, not the archetype's density.
- When moves must be teaching-accurate or highly complex, pure text has limits; motion reference is preferable.
- Identity preservation must appear at the beginning of the prompt (position 1-2) and be reaffirmed at the end for dual-anchor protection against attention decay.
- Negative prompts are as important as positive prompts for I2V quality — always include universal + style + clothing layers.
- Time segments are internal planning tools only; the final prompt uses narrative sequencing ("She opens with...", "Then she...", "In the final moments...").
- Compact versions (55-85 words) ensure critical instructions stay within the model's effective attention window.
- Music descriptions are visual rhythm cues, not actual audio generation instructions.
- Cropped-frame prompts describe only visible actions; never include meta-descriptions like "because the feet are cropped."