# High-Density Choreography Engine

Use this reference after the user has selected a style, audio mode, and supported duration. It converts action-rich descriptions into continuous, beat-driven choreography for a 6-, 10-, or 15-second Grok Imagine 1.5 image-to-video clip.

> **时间戳说明**：本文档中的时间分段（如 0-4s、4-8s）是**编排顺序标记**，用于组织动作的先后关系，**不是模型精确执行的秒数**。I2V 模型按文本顺序生成动作序列，不进行精确计时。在最终 prompt 中，时间分段必须转换为叙事顺序词（`She opens with...`、`Then she...`、`In the final moments...`），不写精确秒数。

## Contents

1. [Core model](#core-model)
2. [Duration profiles](#duration-profiles)
3. [Archetype structure profiles](#archetype-structure-profiles)
4. [Motion realism grammar](#motion-realism-grammar)
5. [Beat and pause grammar](#beat-and-pause-grammar)
6. [Style archetypes](#style-archetypes)
7. [Movement palette](#movement-palette)
8. [High-Risk Movement Substitutions](#high-risk-movement-substitutions)
9. [Transition & Connection Vocabulary](#transition--connection-vocabulary)
10. [First-frame adaptations](#first-frame-adaptations)
11. [Camera binding](#camera-binding)
12. [Spatial Design](#spatial-design)
13. [Prompt assembly](#prompt-assembly)
14. [Validation checklist](#validation-checklist)

## Core model

Build the dance from six interacting layers rather than separate upper- and lower-body lists:

1. **Base groove:** continuous knee rebound, grounded weight exchange, and subtle shoulder response.
2. **Footwork path:** use the lower-body actions prioritized by the selected archetype structure profile.
3. **Gesture path:** use the upper-body actions prioritized by the selected archetype structure profile.
4. **Accent path:** at least two strong hits; the accent form follows the archetype — one freeze-restart event for freeze-keeping archetypes (沉稳锐利, 力量感, 电音), sub-half-beat hit-and-release accents for 短视频律动, and climax accents shaped by the archetype structure profile for all others (bouncy elastic hold, sustained flow peak, turn showcase, soft expansive hold).
5. **Momentum path:** preparation, force, follow-through, balance recovery, and fabric settling.
5. **Groove/accent strategy:** determined by the archetype — Groove-dominant (accents layered within continuous flow, applicable to 弹性流行, 克制流动, 复古摇摆, 松弛柔和, 短视频律动) or Accent-dominant (freeze-restart as core contrast, applicable to 沉稳锐利, 电音). This strategy determines whether the prompt emphasizes "the groove never stops" or "the stop-start contrast."
6. **Dynamic contour:** the overall energy shape of the whole clip — build, peak, release, rest. Determined by the archetype structure profile, not by a uniform formula. Every prompt opens with one sentence describing the contour.

Keep the base groove alive between named actions. Follow the selected duration's phrase structure, but never replace grounded continuity with random motion switching.

Use one recurring motif. Introduce it in the first phrase and reprise it once in the final phrase with a changed direction, hand level, speed, force, or body angle. This creates choreography rather than an exact loop.

### Short-form dance override

When the selected style is 短视频热舞, keep the duration profile's timestamps but override these default events:

- whenever a profile calls for a one-beat freeze, use a pose hit lasting less than half a beat and release immediately;
- keep knee bounce, hip rhythm, and subtle shoulder response alive through every hand pose;
- whenever a profile calls for a half-turn or turn-based feature, use a frontal wide-stance change, alternating cross-step/knee-lift combination, or feet-together rebound with fast two-hand shapes;
- use 2–3 micro-hits across the clip instead of a freeze-restart event;
- stay front-facing and use a completely locked camera;
- treat facial changes—eye contact, smile, playful open-mouth lyric reaction, confident look—as part of the choreography;
- for mirror-selfie sources, lower the phone out of the active dance area during the opening second so both arms can participate; do not force it to remain at face level;
- **strong opening hook**: place a clear, distinctive hit, point, or high-energy stance change within the first 1–1.5 seconds so the clip grabs attention immediately;
- **loop-friendly ending**: end with a final pose and body orientation that is close in energy and silhouette to the opening stance (or the exact first-frame pose), allowing natural seamless looping when the clip restarts.

Do not change these overrides based on duration. Use this explicit short-form duration map:

| Duration | Phrase emphasis | Micro-hits | Frontal feature sequence |
|---|---|---:|---|
| 6s | `0–2` open groove + early hook, `2–4` cross-step/knee-lift variation, `4–6` rebound and finish near opening energy | 2–3 | wide-stance rebound → cross-step/knee lift → feet-together rebound |
| 10s | `0–3` open groove + early hook, `3–6` gesture/step variation, `6–8` fast rebound, `8–10` motif reprise near opening energy | 3 | wide stance → cross-step/knee lift → feet-together bounce → wide finish |
| 15s | `0–4` establish + early hook, `4–8` sustained groove, `8–12` second gesture phrase, `12–15` accelerated reprise near opening energy | 3 | wide stance → lateral rebound → cross-step/knee lift → feet-together bounce → reverse motif → wide finish |

All three durations keep the standard duration profile's phrase boundaries and word ranges. Never make the 6-second version a clipped 10-second prompt or make the 15-second version repeat the 10-second ending.

## Duration profiles

Select exactly one profile. Do not mix timestamp structures or structural beats across durations.

| Duration | Phrases | Structural beats | English length |
|---|---|---|---:|
| 6s | `0–2s`, `2–4s`, `4–6s` | 1 peak beat + 1 motif reprise | 150–220 words |
| 10s | `0–3s`, `3–6s`, `6–8s`, `8–10s` | 2 structural beats (build + payoff) | 190–270 words |
| 15s | `0–4s`, `4–8s`, `8–12s`, `12–15s` | 2–3 structural beats + layered variation | 230–330 words |

> **Duration profiles are time-segment skeletons only.** The phrase boundaries (above) define when each structural beat lands. The actual action density, energy level, and choreographic role of each phrase are set by the selected archetype's Structure Profile — do not impose a uniform per-phrase quota. For 6s, keep choreography compact but readable — roughly one build phrase, one peak phrase, and one settle phrase — with no frantic action stacking.

For every duration, avoid a static pose before the first movement. The freeze is a choreographic accent, not a dead frame: the pose is sharp while breathing, expression, hair, and fabric remain physically alive.

## Archetype Structure Profiles

Each archetype has its own dynamic contour, climax shape, freeze strategy, feature-move type, and density allocation. Do NOT apply a universal four-phase template. Use the duration profile only to define phrase boundaries; the structural role and density of each phrase come from the archetype profile below.

### 弹性流行 / Bouncy Pop

- **Core feel:** light, bouncy, upward energy that gains momentum toward the end
- **Dynamic contour:** low-start build → steady ramp → late acceleration → bright settle
- **Climax position:** final phrase (6s: 4–6s, 10s: 8–10s, 15s: 12–15s)
- **Climax shape:** accelerating gestures + upward energy + arms high/wide
- **Freeze strategy:** no full freeze — final accent + half-beat elastic hold + bouncy settle
- **Feature move:** light hop-rebound / quick direction switch / double-time hand sequence
- **Density guide (15s):** 0–4s low-medium; 4–8s medium; 8–12s medium-high ramp-up; 12–15s high-density peak
- **Rhythmic feel:** gets denser toward the end, front-loaded build with a sprint-finish quality

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Establish & introduce motif:** groove-first, fewer actions, establish bouncy quality and the signature motif
- 4–8s — **Build & travel:** start moving sideways, add layers, off-beat variation
- 8–12s — **Ramp up:** density increases, actions accelerate, build energy for the final phrase
- 12–15s — **Peak & bright settle:** highest density, big arm gestures, upward energy, final hold with elastic bounce

### 沉稳锐利 / Sharp & Grounded

- **Core feel:** weighted, with hit-and-rebound as the core contrast
- **Dynamic contour:** grounded build → heavy impact → hold → second impact → solid finish
- **Climax position:** mid-late (15s: 8–12s, 10s: 6–8s, 6s: 2–4s)
- **Climax shape:** planted stomp / chest hit + one-beat sharp freeze + immediate rebound
- **Freeze strategy:** KEEP the full freeze — this is the archetype where the freeze makes sense as a signature
- **Feature move:** planted half-turn / stomp-rebound / step-turn-step
- **Density guide (15s):** 0–4s medium (building weight); 4–8s medium (building tension); 8–12s high (impact, frozen, restart); 12–15s medium-high (second impact + finish)
- **Rhythmic feel:** heavy downbeats, hit-and-release, weight contrast, alternating build and impact

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Establish weight & identity:** low-center pulse, weighted steps, first planted hit
- 4–8s — **Travel & build tension:** cross-behind, diagonal steps, off-beat accent, prepare for the feature
- 8–12s — **Feature, freeze, restart:** heavy impact, one-beat freeze, rebound on the next beat — THE CLIMAX
- 12–15s — **Second impact & grounded finish:** reprise motif with greater weight, final side hit, heavy settle

### 克制流动 / Controlled Flow

- **Core feel:** continuous, soft-edged, flowing like water; polished and energetic
- **Dynamic contour:** rise → continuous flow → mid body-roll peak → flowing finish
- **Climax position:** mid-late (15s: 8–12s, 10s: 6–8s)
- **Climax shape:** continuous body roll + dynamic weight shift + long arm lines
- **Freeze strategy:** no sharp freeze — use a soft hold / prolonged accent; flow continues throughout
- **Feature move:** dynamic half-turn with continuous body roll / asymmetric long-line sweep
- **Density guide (15s):** 0–4s low-medium (rising); 4–8s medium (flowing); 8–12s high (body-roll peak); 12–15s medium (flowing down to settle)
- **Rhythmic feel:** continuous, soft-edged, undulating, energy moves through the body rather than hitting

**Key structural rule:** use flowing connection words between actions — `dissolves into`, `bleeds into`, `flows into`, `melts into`, `continues into`, `glides into`. Avoid `changes into` and `snaps into`.

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Rise & establish flow:** smooth groove, flowing arm patterns, establish long-line quality
- 4–8s — **Build & weave:** side-to-side flow with asymmetric arms, body-roll buildup, angle change
- 8–12s — **Body-roll peak & line showcase:** dynamic half-turn with continuous roll through the body, peak of energy, long asymmetric lines
- 12–15s — **Release & flowing finish:** gradually open, reprise motif in flowing variation, soft settle with fabric continuing

### 复古摇摆 / Retro Swing

- **Core feel:** syncopated, shoulder-hip counter-rhythm, circular movement, relaxed and buoyant
- **Dynamic contour:** buoyant swing → turn showcase → return swing
- **Climax position:** middle phrase (15s: 4–8s, 10s: 3–6s, 6s: 2–4s)
- **Climax shape:** three-step turn + shoulder-hip counter-rhythm + fabric flare
- **Freeze strategy:** no sharp freeze — pose hold with swing continuing in the hips; the swing never stops
- **Feature move:** three-step turn / heel-toe twist sequence / shoulder-hip counter showcase
- **Density guide (15s):** uniform medium density; swing groove constant; turn showcase adds visual intensity in the middle
- **Rhythmic feel:** syncopation, shoulder-hip counter-rhythm, circular floor paths, swing never stops

**Key structural rule:** base groove is side-to-side swing + shoulder-hip counter — it never stops. All named actions layer on top of the swing; they do not replace it.

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Establish swing & motif:** side-to-side swing with shoulder-hip counter, introduce the motif (heel-toe twist or finger-snap gesture)
- 4–8s — **Turn showcase & fabric flare:** three-step turn, arm wave through the turn, fabric flares, shoulder-hip rhythm continues throughout
- 8–12s — **Return swing & variation:** swing returns to front, new gesture variation, alternating shoulder rolls
- 12–15s — **Swing reprise & buoyant finish:** reprise the opening motif with variation, buoyant settle with swing continuing through the last beat

### 松弛柔和 / Relaxed & Soft

- **Core feel:** continuous, lagging, soft, breathing — never static
- **Dynamic contour:** float → small swells → open → soft landing
- **Climax position:** mid-late expansive moment (15s: 8–12s)
- **Climax shape:** expansive arm sweep + body angle change + soft hold (an expansive moment, not an explosion)
- **Freeze strategy:** no freeze — slow hold / sustained expansion; breathing continues through the hold
- **Feature move:** controlled angle change with flowing arms / gentle weight release / gradual arm sweep
- **Density guide (15s):** overall low density but continuous; slightly more during the expansive middle-late phrase; quality over quantity
- **Rhythmic feel:** slow, soft-edged, breath-like, no hard accents, lag and follow-through

**Key structural rule:** never use sharp-edged words — no `sharp`, `snaps`, `stomps`, `hits`, `bouncy`, `fast`, `quick`, `punchy`. Use `glides`, `flows`, `sways`, `settles`, `soft accents`, `gentle`, `gradual`.

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Float & establish softness:** gentle sway, soft knee pulse, flowing arm patterns, establish relaxed quality
- 4–8s — **Small swells & gradual build:** side glide with arm wave, weight shifts, subtle shoulder roll, gentle increase in range
- 8–12s — **Expansive peak:** wide flowing arm sweep with body angle change, soft sustained hold, fabric flows and settles
- 12–15s — **Soft landing & release:** gradually return, reprise the opening motif in softer form, gentle settle

### 电音 / Electronic (Popping)

- **Core feel:** strong contrast — instantly tight on hit, instantly loose on release; stop-start is the core; mechanical
- **Dynamic contour:** mechanical pulse → acceleration → dime-stop → restart explosion
- **Climax position:** mid-late (15s: 8–12s, 10s: 6–8s)
- **Climax shape:** mechanical freeze / dime-stop → sudden direction switch → double-time restart
- **Freeze strategy:** KEEP the freeze, but as a mechanical dime-stop — this is the soul of Popping / electronic dance
- **Feature move:** step-turn-step robot / stop-start direction switch / full-body mechanical hit
- **Density guide (15s):** 0–4s low-medium (pulsing); 4–8s medium (accelerating); 8–12s high (hit + dime-stop + restart); 12–15s high (explosive restart + finish)
- **Rhythmic feel:** strong stop-start contrast, hit-then-release, mechanical pulse, dime-stop as climax

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Establish pulse & identity:** compact knee pulse, mechanical foot pressure, first chest hit + release, arm wave
- 4–8s — **Accelerate & layer:** faster compact steps, angular arm cuts, robot isolations, build toward dime-stop
- 8–12s — **Dime-stop & restart:** full mechanical hit, dime-stop freeze, sudden direction switch, explosive restart on the next beat — CLIMAX
- 12–15s — **Explosive finish & mechanical settle:** rapid direction changes, accelerated hand cuts, final locked hit, settle with residual tension release

### 短视频律动 / Short-form Dance Challenge

- **Core feel:** fast, bouncy, attention-grabbing, front-facing, loop-friendly
- **Dynamic contour:** strong hook → build → dense micro-hits → loop return
- **Climax position:** opening 1–1.5s (hook) + middle dense hits
- **Climax shape:** opening explosive hit → 2–3 micro hit-and-release → loop-friendly ending
- **Freeze strategy:** no full freeze — only sub-half-beat micro-hits that release immediately back into the groove
- **Feature move:** frontal wide-stance change / cross-step + knee lift combination / feet-together bounce with centered hand shape
- **Density guide:** high density throughout; opening hook is densest; middle builds; ending matches opening energy
- **Rhythmic feel:** 128–132 BPM, bouncy, hit-and-release, front-facing only

**Key rules (kept from the existing short-form spec):** completely locked camera, no turns, strong early hook within 1–1.5s, loop-friendly ending, facial expression as part of the choreography, lower the phone first for mirror-selfie sources.

**Phrase-by-phrase structural role (15s):**
- 0–4s — **Hook & establish:** explosive camera-directed point from the start, wide-stance rebound, establish the challenge groove and first micro-hit
- 4–8s — **Sustain & density:** wide-stance groove with wrist flick / cheek-level gestures, cross-step + knee lift, second micro-hit with shoulder fists
- 8–12s — **Build & facial play:** feet-together elastic rebounds, overhead arm into centered two-hand shape, alternating expressions, third micro-hit
- 12–15s — **Reprise & loop return:** accelerate hand changes, reprise the opening open-palm motif at a new height, land the final micro-hit, hold a loop-friendly pose close to the opening silhouette

## Motion realism grammar

Use the **prepare → drive → follow → recover** pattern for every turn, jump, sharp direction change, or powerful hit.

### Prepare

- shifts weight onto the supporting foot before turning;
- bends the knees slightly before a hop;
- draws the elbow or shoulder back before a punch or arm cut;
- lets the torso counter-rotate before changing direction.

### Drive

- pushes through the planted foot;
- straightens from the knee rebound into the beat hit;
- initiates the arm from the shoulder rather than teleporting the hand;
- lets the center of mass travel toward the destination foot.

### Follow-through

- allows wrists and fingers to finish after the arm;
- allows shoulders and head to respond after the torso;
- lets skirt, sleeves, hair, and accessories lag slightly behind the body;
- continues arm flow during a turn instead of rotating as a rigid statue.

### Recover

- lands through soft knees;
- places weight clearly over the new supporting foot;
- regains balance before the next direction change;
- lets fabric flare, settle, and catch up naturally;
- restarts from the rebound rather than snapping to an unrelated pose.

Prefer concrete physical language:

- `grounded weight transfer`
- `pushes from the planted foot`
- `lands through soft knees`
- `shoulders counter-rotate naturally against the hips`
- `arms initiate from the shoulders with wrist and finger follow-through`
- `regains balance before changing direction`
- `fabric trails slightly, then settles`

## Beat and pause grammar

### Music-sync mode

Request a clear style-matched 4/4 dance beat. Use the archetype tempo range as guidance, not as a rigid musical-analysis claim.

Include:

- `movement accents land clearly on the kick and snare`;
- for freeze-keeping archetypes (沉稳锐利, 力量感, 电音): `a short musical break matches the one-beat sharp freeze, then on the next beat the feet restart, knees rebound, and the opposite hand gesture fires together`;
- for no-freeze archetypes (弹性流行, 克制流动, 复古摇摆, 松弛柔和): `the music shapes a sustained peak / turn showcase / expansive moment instead of a break, keeping the groove continuous`;
- for 短视频热舞: `no musical break — bind 2–3 brief pose hits to kick/snare transients, each shorter than half a beat, released immediately back into the groove`.

Do not describe unrelated dialogue, ambience, or cinematic sound effects that compete with the beat.

For 短视频热舞, use a punchy 128–132 BPM dance-pop/K-pop challenge beat. Omit the musical break. Bind 2–3 pose hits to kick/snare transients, each shorter than half a beat, and return immediately to the groove.

### Motion-only mode

Do not mention generated music, soundtrack, sound, kick, or snare. Use:

- `steady implied 4/4 pulse`;
- `on the strong beat`;
- `off-beat accent`;
- for freeze-keeping archetypes: `one-beat sharp freeze` + `rebounds immediately on the next beat`;
- for flowing/swing/soft archetypes: `sustained peak hold` (flowing), `continuous swing roll` (swing), `soft accent and release` (soft).

For 短视频热舞, use `brief hit-and-release accent lasting less than half a beat` and state that the knee/hip pulse continues through the pose. Do not request a full freeze.

### Accent distribution

The climax accent lands at the selected archetype's designated position in its Structure Profile — not at a fixed mid-phrase slot. Sharp-heavy archetypes (沉稳锐利, 电音) freeze at their designated mid-late slot; 复古摇摆 peaks in the middle phrase; 弹性流行 peaks in the final phrase; flowing and soft archetypes hold a peak/showcase/expansive form otherwise. The timing always follows the selected archetype's structure profile.

| Duration | First hit | Off-beat variation | Climax accent (archetype form) | Final accent |
|---|---|---|---|---|
| 6s | within 0–2s | within 2–4s | climax at the archetype's designated position (mid 2–4s for sharp/heavy, final 4–6s for 弹性流行, peak/showcase/expansive form otherwise) | within 4–6s |
| 10s | within 0–3s | within 3–6s | climax at the archetype's designated position (mid 6–8s for sharp/heavy, 3–6s for 复古摇摆, final 8–10s for 弹性流行, peak/showcase form otherwise) | within 8–10s |
| 15s | within 0–4s | within 4–8s | climax at the archetype's designated position (8–12s for sharp/heavy, 4–8s for 复古摇摆, final 12–15s for 弹性流行, peak/showcase form otherwise) | within 12–15s |

Do not write `keeps moving nonstop` — it conflicts with the planned climax accent (a freeze for sharp/heavy archetypes, a sustained hold or peak for others). Write `maintains the base groove between intentional beat accents`.

## Style archetypes

### Archetype defaults

| Archetype | Tempo guidance | Base groove | Motion quality | Feature move | Camera | Strategy |
|---|---|---|---:|---|
|---|---:|---|---|---|---|
| 弹性流行 | 112–124 BPM | springy knee bounce + light weight exchange | bouncy, quick, bright | light hop or clean half-turn | stable front wide | Groove 主导 |
| 沉稳锐利 | 100–116 BPM | grounded knee pulse + weighted steps | sharp, decisive, controlled | planted half-turn or stomp-rebound | stable front wide, optional slight low angle | Accent 主导 |
| 沉稳锐利（电音） | 122–128 BPM | compact pulse + precise foot taps | mechanical accents with physical recovery | step-turn-step or stop-start direction switch | stable front wide | Accent 主导 |
| 克制流动 | 114–124 BPM | strong active knee rebound + continuous dynamic weight transfer with pronounced hip drive and body rolls that create clear curves | energetic, polished, continuous high drive | dynamic half-turn or continuous body-roll feature with rebound | one slow front-to-3/4 arc allowed | Groove 主导 |
| 复古摇摆 | 108–116 BPM | side-to-side swing + shoulder-hip counter rhythm | buoyant, circular, relaxed | three-step turn | subtle side tracking | Groove 主导 |
| 松弛柔和 | 90–104 BPM | loose weight sway + soft knee pulse | relaxed but continuously dancing | small angle change, no explosive jump | stable front wide | Groove 主导 |
| 短视频律动 | 128–132 BPM | continuous knee bounce + side-to-side hip groove + shoulder response | playful, fast, elastic, hit-and-release | frontal wide stance, cross-step/knee lift, or feet-together rebound | completely locked front wide | Groove 主导 |

### Style modifiers

| Style | Preferred lower-body motifs | Preferred upper-body motifs | Expression and special handling |
|---|---|---|---|
| 动感节奏 | side step, step-touch, cross step, half-turn, rebound step | point, open palms, fist accent, arm swing, shoulder hit | confident and lively; versatile high density |
| 曲线展现 | high-energy side step with strong rebound, pronounced diagonal weight shift + powerful hip drive, continuous body roll, dynamic half-turn with rebound, step-touch | long arm extension, asymmetric arms, wrist rotation, shoulder-to-open gesture, body-roll coordination with strong hip drive | confident and composed with continuous high drive; emphasize powerful curve-creating weight shifts, pronounced hip accents and fabric response; use safe silhouette wording; **very high dynamic energy, never slow** |
| 可爱偶像 | light step-touch, side step, small hop, direction switch | V-sign, face frame, open palms, small heart, quick wave | cheerful with frequent smiles |
| 自信时尚 | deliberate side step, cross-behind, angle switch, half-turn | precise point, asymmetric extension, open-close line, wrist finish | confident and focused |
| 街头酷感 | grounded bounce, diagonal step, stomp-rebound, cross step, low-center groove | sharp point, fist pose, arm cut, elbow accent, chest or shoulder hit | cool with a playful edge; favor Hip-hop / Popping isolation language |
| 俏皮活泼 | bouncy side step, toe tap, small hop, quick step-touch | V-sign, finger frame, quick wave, point-and-retract | playful and bright |
| 力量感 | weighted side step, knee lift, stomp, planted half-turn, grounded rock | fist pump, overhead raise, sharp open, strong side cut, decisive hit | focused and intense; emphasize weight and impact |
| 元气满满 | rebound step, small hop, side step, knee lift | overhead open, wide palms, energetic swing, quick point | bright with frequent big smiles |
| 韩系女团 | clean step-touch, cross step, pivot, direction switch | precise chest-level positions, X-open, hand frame, point, finger wave, clean point choreography | confident and sweet; prioritize exact hand timing and camera-aware poses |
| 日系轻快 | light side step, toe tap, small cross, angle change | gentle wave, palms together then open, soft clap, cheek-level point | warm, light smile |
| 冷艳气场 | smooth side step, deliberate transfer, angle change, controlled half-turn | long lines, precise palm, slow-fast arm sweep, asymmetric hold | calm and slightly distant; never become static posing |
| 复古摇摆 | swing step, heel-toe twist, forward-back rock, three-step turn | arm wave, finger snap gesture, shoulder roll, palms drawing small circles | relaxed smile and continuous swing |
| 电音律动 | compact fast steps, heel-toe twist, sharp direction switch, step-turn-step, robot isolation steps | angular cuts, locked-arm accent, point-retract, rapid hand level changes, dime-stop or mechanical hit | focused; strongest stop-start contrast; use Popping-style hit-and-release |
| 甜美少女 | light side step, toe tap, small cross, step-touch | heart, face frame, V-sign, soft clap, quick cheek wave | sweet with frequent soft smiles |
| 慵懒随性 | loose transfer, relaxed side step, cross-behind, angle change | casual arm swing, one-hand pose, relaxed point, shoulder roll | relaxed but maintain the base groove |
| 柔和节奏 | flowing side step, controlled transfer, toe point, half-turn | arm wave, open palms, wrist rotation, high-to-low sweep | calm and pleasant; keep the density consistent with the archetype's structure profile |
| 短视频热舞 | wide stance, side-to-side rebound, alternating cross step, compact knee lift, feet-together bounce | camera point, open palm, wrist flick, cheek-level gesture, compact fists, overhead arm, two-hand center shapes | direct eye contact with changing playful expressions; micro-hits only, no full freeze or turn; strong early hook + loop-friendly final pose |

### Style vocabulary profiles

#### 弹性流行 / Bouncy Pop

- **Signature moves:** side step → point-and-retract → open palm rebound; overhead open → swing down → cross-body arm change → wide finish; step-touch → shoulder bounce layer → quick direction switch.
- **Transitions:** `rebounds into`, `springs into`, `bounces through`, `bounces into`.
- **Spatial patterns:** mid-level mostly, rises to high at climax; lateral floor path with a final travel burst.
- **Never does:** heavy stomps, pronounced body rolls, mechanical dime-stops, sharp angular hits, slow detached sweeps, purely cutesy gestures (this is energetic, not cute).

#### 沉稳锐利 / Sharp & Grounded

- **Signature moves:** stomp → rebound → chest hit with shoulder accent; cross-behind step → diagonal arm cut → planted lock; weighted side step → elbow accent → direction switch with hit.
- **Transitions:** `loads into`, `drives into`, `plants into`, `impacts into`, `recovers into`.
- **Spatial patterns:** low-center groove base, rises on hits; diagonal and lateral floor travel; mostly front-facing with sharp angle changes.
- **Never does:** light bouncy hops, cute gestures, flowing body rolls, soft holds, wrist flicks, gentle sways, long flowing lines.

#### 克制流动 / Controlled Flow

- **Signature moves:** body roll from chest through hips → asymmetric arm sweep → weight release; long arm extension → wrist rotation finish → flowing transition into the next shape; side-to-side weight shift with hip drive → arm wave → angle change into a long line.
- **Transitions:** `flows into`, `dissolves into`, `bleeds into`, `melts into`, `continues into`, `glides into`.
- **Spatial patterns:** full vertical range for line showcases; 3/4 angle for silhouette; fluid arcing floor path.
- **Never does:** sharp snaps, stomps, mechanical hits, dime-stops, cute/playful gestures, abrupt direction changes, bouncy hops.

#### 复古摇摆 / Retro Swing

- **Signature moves:** side-to-side swing with shoulder-hip counter → heel-toe twist → finger-snap gesture; three-step turn + arm wave through the turn → swing return; forward-back rock → alternating shoulder rolls → hip accent.
- **Transitions:** `rocks into`, `swings into`, `twists into`, `rolls into`, `sways through`.
- **Spatial patterns:** mid-level mostly; circular and side-to-side floor path; turn showcase uses full angles.
- **Never does:** sharp freeze, mechanical hits, stomps, straight-line rigidity, cute idol gestures, body-roll emphasis, angular arm cuts.

#### 松弛柔和 / Relaxed & Soft

- **Signature moves:** sway + soft knee pulse → arm wave from shoulder → weight glide; high-to-low flowing sweep → gentle expansion → soft settle; side glide → gradual arm rise → soft hold with breathing.
- **Transitions:** `glides into`, `sways into`, `softens into`, `settles into`, `gradually releases`, `melts into`.
- **Spatial patterns:** full-body expansion and contraction; slow flowing floor path; soft angle changes.
- **Never does:** stomps, sharp hits, fast switches, freeze, mechanical movement, bouncy hops, rapid gestures, angular shapes.

#### 电音 / Electronic (Popping)

- **Signature moves:** chest hit → release → traveling arm wave → dime-stop; robot isolation (shoulders + chest) → point-and-retract → angular cut → full mechanical hit; heel-toe twist → lock → sudden direction switch → reverse hit.
- **Transitions:** `snaps into`, `locks into`, `cuts into`, `switches into`, `hits into`, `releases into`.
- **Spatial patterns:** mid-low base level, locks on hits; sudden floor path changes; angular direction switches.
- **Never does:** flowing sweeps, soft sways, bouncy light hops, cute gestures, body-roll emphasis, smooth transitions, gentle movement.

#### 短视频律动 / Short-form Dance Challenge

- **Signature moves:** wide-stance rebound → camera point → wrist flick → micro-hit; cross-step + compact knee lift → shoulder-level fists → release → bounce back; feet-together bounce → overhead arm → centered two-hand shape → brief hold.
- **Transitions:** `flicks into`, `snaps into`, `bounces through`, `switches into`.
- **Spatial patterns:** strictly front-facing; mid-level with high and low accents; no travel — vertical level changes only.
- **Never does:** turns, side travel, 3/4 angles, long freezes, slow movement, body rolls, camera motion, flowing transitions.

## Movement palette

Choose movements that fit the image and style. Do not use every item. Prefer precise action grammar over vague style names.

### Lower-body and direction changes

- grounded side steps with clear weight transfer;
- step-touch with knee rebound;
- cross step or cross-behind step;
- forward-back rock step;
- diagonal travel step;
- heel-toe twist;
- toe-tap sequence;
- stomp then rebound;
- knee lift into a planted step;
- rebound step or bounce-bounce-step;
- small hop with soft-knee landing;
- quick body-angle switch;
- step-turn-step;
- controlled 180-degree half-turn;
- three-step turn for retro swing;
- low-center groove with continuous bounce (Hip-hop base);
- lateral step with chest isolation timing;
- planted lock after a kick or wrist roll (Locking);
- compact robot isolation steps (Popping).

### Upper-body, hands, shoulders, and head

- directional point then retract;
- open palms then close to a compact pose;
- V-sign or finger heart;
- face frame then open;
- hands together then spread;
- X-arms then sharp open;
- one arm high and one low, then switch;
- shoulder bounce layered over steps;
- shoulder hit with head accent;
- arm wave from shoulder to fingertips;
- rolling forearms;
- wrist rotation after an arm extension;
- fist pump or strong overhead raise;
- sharp arm cut or angular elbow change;
- quick cheek-level wave;
- head turn and return to camera;
- chest pop / hit timed to snare (Popping);
- dime-stop after a hit (Popping);
- continuous wave traveling through body (Popping);
- robot isolation of chest, shoulders or arms (Popping);
- wrist roll into a clear lock (Locking);
- sharp point after lock (Locking);
- clean point choreography with precise hand positions (K-pop / 韩系女团);
- body roll or controlled contraction-release (Jazz / contemporary feel);
- tutting geometric hand shapes (when style allows).

### Genre-flavored action grammar (use selectively)

Prefer these concrete terms when the selected style matches:

- **Hip-hop / 街头酷感 / 力量感**: low-center groove, bounce, rock, isolation, grounded footwork, chest or shoulder hit on the beat.
- **Popping / 电音律动**: pop/hit, dime-stop, wave, robot isolation, sharp stop-start contrast; hit then immediately release tension.
- **Locking**: lock, point, wrist roll, kick into lock, exaggerated freeze with funky attitude.
- **K-pop / 韩系女团 / 可爱偶像**: clean point choreography, precise hand levels, sharp direction changes, camera-aware poses, synchronized feel even in solo.
- **Jazz / 自信时尚**: jazz walk energy, sharp arm lines, body roll, controlled kick or turn preparation.
- **短视频热舞**: frontal wide stance, side-to-side rebound, compact knee lift, camera point, wrist flick, micro hit-and-release; keep everything readable and front-facing.

### Useful bindings

- `cross-steps to the right while the hands switch from a compact frame to open palms`;
- `hits the planted left step and right-arm point on the same strong beat`;
- `layers quick shoulder bounces over the step-touch pattern`;
- `changes to a 3/4 body angle as one arm rises and the other retracts`;
- `keeps the arm wave flowing through the half-turn`;
- `lands through soft knees while the hands snap into an X, then open on the rebound`;
- `executes a chest hit on the snare then immediately releases into a continuous wave`;
- `wrist-rolls into a clear lock, holds the freeze for a beat accent, then rebounds with a point`;
- `delivers clean point choreography with precise hand positions while the knees keep the bounce alive`.

### Archetype Quick-Pick Index

Use these curated selections when building a prompt for each archetype. They are pulled from the palette above and tuned to each archetype's feel.

- **弹性流行:** side step, step-touch, rebound step, quick direction switch; point-and-retract, open palms, shoulder bounce, overhead open; small hop (as knee-lift rebound).
- **沉稳锐利:** stomp-rebound, cross-behind, weighted side step, planted lock; chest hit, fist pose, diagonal arm cut, elbow accent; low-center groove.
- **克制流动:** flowing side step, weight glide, half-turn-pivot; body roll, asymmetric arm sweep, wrist rotation, long-line extension; arm wave.
- **复古摇摆:** swing step, heel-toe twist, three-step turn, forward-back rock; arm wave, finger-snap gesture, shoulder roll, palms in small circles.
- **松弛柔和:** side glide, toe point, controlled transfer; arm wave from shoulder, open palms, high-to-low sweep, gradual arm rise.
- **电音:** compact fast steps, heel-toe twist, step-turn-step, direction switch; chest hit, dime-stop, angular cuts, point-retract, robot isolation.
- **短视频律动:** wide stance, side-to-side rebound, cross-step + knee lift, feet-together bounce; camera point, wrist flick, cheek-level gesture, shoulder fists, overhead arm, centered two-hand shapes.

## High-Risk Movement Substitutions

Some movements frequently produce twisted limbs, sliding feet, distorted faces, or stiff posing in Grok Imagine output. Replace them with the safer, more reliable alternatives below. The substitutions keep the dance energetic while protecting visual quality.

| High-risk move | Why it often looks bad | Safe substitutions (priority order) |
|---|---|---|
| Half-turn / half rotation | twisted torso, sliding feet, face deformation, clothing mix-ups | 1. **Body-angle change** — shoulder-led angle shift with clear weight transfer, feet barely move<br>2. **Pivot on planted foot** — single-foot pivot with visible prepare + recover<br>3. **Step-turn-step** — three-step turn, explicit weight on every step |
| Jump / hop | unstable landing, elongated/distorted limbs, heels separate from floor unrealistically | 1. **Deep knee bend → rebound** — bend-spring, grounded with airborne feel<br>2. **Knee lift + planted stomp** (heavy styles) — impact without losing footing<br>3. **Relevé-style heel raise** (elegant/soft styles) — graceful, controlled |
| X-arms freeze | stiff like a cross, flat shoulders, no layering | 1. **Asymmetric high-low arms** — one up, one down, dynamic<br>2. **One extended + one retracted** — actual tension across the body<br>3. **Angled shoulders, hands at different levels** — tilted line + height contrast |
| Direct forward-point | ugly hand shape, stiff arm, odd perspective | 1. **Side-point with wrist rotation** — clean lines, natural wrist<br>2. **45° diagonal point** (up or down) — dynamic angle<br>3. **Point-and-retract with flick** — speed and recovery |
| Both arms wide open | looks like calisthenics, flat, stiff | 1. **One arm high, one low** — height contrast<br>2. **One forward, one back** — depth contrast<br>3. **Open-close alternation** — rhythmic<br>4. **Shoulder-led open** — shoulders initiate, hands follow |
| Cross step | feet collide, unstable center, leg distortion | 1. **Step-touch with clear weight transfer** — stable and clean<br>2. **Diagonal travel step** — directional and readable<br>3. **Cross-behind step** — safer than crossing in front |
| Body roll | moderation risk, distorted spine | 1. **Shoulder-to-hip wave with fabric emphasis** — undulation described via fabric, not anatomy<br>2. **Weight-driven S-curve shift** — silhouette over muscle<br>3. **Spiral arm + body-angle change** — visual flow without anatomical emphasis |
| Stomp | foot deformation, footwear damage, unnatural impact | 1. **Weighted plant with knee bend** — heavy feel, controlled<br>2. **Heel-toe rock with emphasis** — rhythmic and weighty<br>3. **Knee drive into planted step** — impact via the knee line |

Use the substitution whenever the source frame or style makes the high-risk move unsafe. Adjust the substitute to the archetype's vocabulary (e.g., 克制流动 uses "Relevé-style heel raise", 电音 uses "step-turn-step", 弹性流行 uses "body-angle change").

## Transition & Connection Vocabulary

The connection words between actions carry half the style identity. Use the transition set matched to the selected archetype instead of generic "changes into". Each timestamped phrase should contain at least one style-matched connection word.

| Connection type | Expressions | Applies to archetypes |
|---|---|---|
| Bouncy / elastic | `rebounds into`, `springs into`, `bounces through`, `bounces into` | 弹性流行, 元气满满, 俏皮活泼, 短视频律动 |
| Weighted impact | `loads into`, `drives into`, `plants into`, `impacts into`, `recovers into` | 沉稳锐利, 力量感, 街头酷感 |
| Flowing / gentle | `flows into`, `dissolves into`, `bleeds into`, `melts into`, `continues into`, `glides into` | 克制流动, 柔和节奏, 松弛柔和, 冷艳气场, 慵懒随性 |
| Sharp / mechanical | `snaps into`, `locks into`, `cuts into`, `switches into`, `hits into` | 电音, 街头酷感, 力量感 |
| Swing / circular | `rocks into`, `swings into`, `twists into`, `rolls into` | 复古摇摆, 慵懒随性 |
| Generic (last resort) | `transitions into`, `changes into` | all styles — avoid where possible |

Rules:
- Pick the transition set from the selected archetype's row.
- Use at least one style-matched transition per timestamped phrase.
- `changes into` / `transitions into` are acceptable only as a last resort when no other word fits — prefer specificity.

## First-frame adaptations

Adapt only what the image makes unsafe. Do not lower the overall sense of action.

### Full body, clear limbs, flat or athletic footwear

- use the full movement palette;
- allow one controlled half-turn or light hop;
- allow 2–3 direction changes;
- keep the stable full-body framing.

### High heels, tight skirt, or unstable footwear

- use controlled side steps, step-touch, toe taps, deliberate cross-behind steps, planted pivots, and small knee bends;
- replace a jump with a heel-grounded rebound or sharp knee-rise accent;
- avoid fast shuffles, wide slides, repeated hops, aggressive stomps, and rapid spins;
- preserve density through controlled shoulder, arm, and head work without reducing the archetype's structure;
- explicitly state `clear weight transfer keeps the heels stable`.

### Feet cropped or lower body partly hidden

- warn that lower-body fidelity is limited;
- avoid jumps, spins, fast footwork, and precise heel-toe claims;
- use small planted steps, visible knee rhythm, torso angle changes, shoulders, arms, hands, and head to preserve density;
- do not force an abrupt zoom-out that contradicts the exact first frame;
- use the widest stable framing compatible with the source image.

### Hands cropped or occluded

- avoid finger-detail-dependent sequences at the start;
- begin with shoulder, elbow, and broad arm patterns;
- introduce hand shapes only after the arms move into a clearly visible area;
- preserve the upper-body density using shoulder and head changes where needed, following the archetype's structure profile.

### Narrow space or nearby obstacles

- replace wide travel with in-place step-touch, compact cross steps, angle changes, and rebound patterns;
- keep arm extensions within the visible free space;
- use camera stability instead of trying to reveal nonexistent space.

### Long loose sleeves, layered skirt, or accessories

- favor turns, arm waves, stops, and rebounds that show fabric lag and settling;
- mention realistic sleeve, hem, hair, and accessory inertia once, not after every action.

### Mirror selfie with a phone

- for standard styles, adapt phone handling to the user's preference and available free hand;
- for 短视频热舞, begin by smoothly lowering the phone out of the active dance area within the opening second;
- after lowering it, prioritize fluent two-hand choreography and do not repeatedly mention the phone;
- prevent duplicate phones, reappearance at face level, or abrupt prop teleportation;
- keep mirror geometry and the single reflected subject coherent.

## Camera binding

Keep camera directions subordinate to choreography:

- fast footwork or hops → stable wide frame with micro drift only;
- half-turn → one subtle same-direction follow, then settle;
- sharp freeze → locked camera for the accent;
- final pose → hold composition without pushing in;
- curve/fashion/cool styles → at most one slow front-to-3/4 arc during a middle phrase;
- cropped source → preserve source-compatible framing rather than abruptly inventing a full-body composition.
- short-form dance → completely locked original front-facing full-body framing; no drift, turn follow, arc, push, or orbit.

## Spatial Design

Choreography reads richer when it moves through vertical levels, floor patterns, and body angles with purpose. Do not use these to count or to "fill" a phrase — use them to give the dance shape.

### Vertical levels

- **High:** overhead reaches, raised arms, above-head shapes.
- **Mid:** chest / shoulder / face level, front-of-body gestures (the default).
- **Low:** near-hips, knee level, downward reach, low-center stance.

**Rule:** vary at least two levels across the clip. Raise the level at the climax (peak energy), hold stable levels during low-energy groove phrases. Do not stay frozen at one level the whole time.

### Floor patterns

- Side-to-side lateral; diagonal travel; forward-back rock; V-shape (out then in); circular / arcing; in-place (no travel).

**Rule:** use the archetype's preferred pattern (see Style vocabulary profiles): 弹性流行 lateral, 沉稳锐利 diagonal/lateral, 克制流动 arcing, 复古摇摆 circular/side-to-side, 松弛柔和 slow flowing, 电音 sudden changes, 短视频律动 in-place front-facing only.

### Body angles

- Front-facing; 3/4 angle; side profile; back-facing (rare).

**Rule:** angle changes need a purpose — to show a line, create contrast, execute a turn feature, or face the camera for a gesture. Do not change angle just to add counts. Sharp styles snap angles; flowing styles drift through them; soft styles settle into them gradually.

## Prompt assembly

Use this semantic order; write natural prose rather than headings if the result reads more smoothly:

1. 先行锚定：exact first frame + identity preservation + selected duration + selected style;
2. music-sync or implied-pulse sentence;
3. dynamic contour sentence (one sentence describing the clip's overall energy shape);
4. base groove sentence (concrete action grammar — low-center bounce, continuous knee rebound, grounded groove — not vague "dancing");
5. every sequential phrase from the duration profile, each filled by the archetype's structural role and using style-matched connection words (bind upper and lower body);
6. spatial design note (one or two clauses: level changes, angle purpose);
7. physical realism + clothing response;
8. expression + camera;
9. 末尾重申：identity preservation (shortened form) + failure prevention.

Use the selected duration's English ranges: 150–220 words for 6s, 190–270 for 10s, or 230–330 for 15s (full version). Compact version: 55–75 for 6s, 60–80 for 10s, 65–85 for 15s. Prefer one precise sentence per time segment. Avoid repeating the same global constraint in multiple places. For 短视频热舞, ensure the opening phrase contains a clear early hook and the final phrase ends near the opening energy/silhouette.

> - Vary sentence openings — do not start every phrase with "From X–Y seconds, she...". Use narrative transitions: `She opens with...`, `Then she...`, `Moving into the middle...`, `In the final moments...`. Time segments are for internal choreographic planning only — the final prompt uses narrative sequencing.
> - Use at least one style-matched connection word per sequential phrase.
> - Diversify verbs — avoid overusing `changes` / `switches` / `does`.
> - Weave preparation and recovery into the action phrases rather than listing them as detached sentences.
> - The dynamic-contour sentence describes the WHOLE clip shape; do not restate the same idea inside the per-phrase descriptions.

## Validation checklist

Before returning the final prompt, verify all items:

### Universal (all archetypes)

- [ ] Starts from the exact first frame and specifies one continuous take of the selected 6-, 10-, or 15-second duration.
- [ ] Uses the selected style, audio mode, and duration.
- [ ] Contains every sequential phrase from exactly one matching duration profile.
- [ ] Contains one dynamic-contour sentence describing the overall energy shape of the clip.
- [ ] Maintains a base groove between intentional accents.
- [ ] Uses at least one signature move sequence from the selected archetype's vocabulary.
- [ ] Has connective tissue between actions — transitions, weight transfers, preparations, recoveries — rather than disconnected pose stacking.
- [ ] Contains at least two beat accents.
- [ ] Has a clear feature / climax moment in the archetype's designated position.
- [ ] Ends with a half-beat pose followed by a natural grounded settle.
- [ ] Shows preparation, weight transfer, landing, follow-through, and recovery for major moves.
- [ ] Describes outfit-specific fabric response.
- [ ] Uses a stable source-compatible camera.
- [ ] Preserves identity, clothing, and background.
- [ ] Uses safe language (no anatomical-emphasis red flags).
- [ ] Falls within the selected English range.
- [ ] Compact version in 55-85 word range; full version in matching duration range.
- [ ] Identity preservation appears at prompt position 1-2 and at the end.
- [ ] Negative prompt includes universal + style + clothing layers.
- [ ] Time segments converted to narrative sequencing in the final prompt (no "From X-Y seconds").
- [ ] Background stability described (`background remains stable and unchanged`).
- [ ] Cropped-frame prompts contain no meta-descriptions (e.g., "because the feet are cropped").
- [ ] Music-sync mode does not imply the model generates real audio.
- [ ] Chinese prompt labeled as "for review only".

### Archetype-specific (check the items for the selected archetype)

- **弹性流行 / 元气 / 俏皮:** [ ] late acceleration / peak in the final phrase [ ] no full freeze — elastic hold instead [ ] uses bouncy/elastic transition words.
- **沉稳锐利 / 力量感 / 街头酷感:** [ ] has one-beat sharp freeze + immediate rebound [ ] shows weighted / impact quality [ ] at least one planted hit.
- **克制流动 / 自信时尚 / 冷艳 / 曲线:** [ ] no sharp freeze [ ] flowing transition words throughout [ ] has a body-roll or long-line peak.
- **复古摇摆:** [ ] side-to-side swing never stops [ ] shoulder-hip counter-rhythm [ ] has a turn showcase [ ] no sharp freeze.
- **松弛柔和 / 柔和 / 慵懒:** [ ] no sharp hits or freeze [ ] soft quality throughout [ ] has an expansive / soft-hold moment.
- **电音:** [ ] has a dime-stop or mechanical freeze [ ] clear stop-start contrast [ ] hit-then-release pattern.
- **短视频律动:** [ ] strong hook within 1–1.5s [ ] 2–3 sub-half-beat micro-hits [ ] no full freeze [ ] locked front camera [ ] loop-friendly ending.

### Quality checks

- [ ] Style-matched connection words used; `changes into` not overused.
- [ ] No stacked disconnected poses — each action has preparation + execution + recovery.
- [ ] High-risk movements avoided or used only in safe-substitution form.
- [ ] Action density follows the archetype's structure profile, not a uniform pace.
- [ ] At least two vertical level changes.
- [ ] Direction / angle changes serve a purpose (show line, create contrast, execute feature).
- [ ] Sentence structure varies — not every phrase opens with "From X–Y seconds".

## Generation Parameters Reference

以下参数建议用于指导用户在生成平台上的设置。在每次回答的结尾独立输出。

### 通用参数

| 参数 | 范围 | 默认 | 说明 |
|---|---|---|---|
| Motion / FPS | 2-4 | 3 | 舞蹈动作幅度控制 |
| CFG / Guidance | 5-8 | 6 | 提示词遵从度 |
| Steps | 20-30 | 25 | 去噪步数 |

### 按 Archetype 的参数建议

| Archetype | Motion | CFG | 原因 |
|---|---|---|---|
| 弹性流行 / 短视频律动 | 3-4 | 5-6 | 高密度动作，低 CFG 防变形 |
| 沉稳锐利 / 电音 | 2-3 | 6-7 | 有定格，motion 不宜高 |
| 克制流动 | 2-3 | 6-7 | 流畅需要中等 motion |
| 复古摇摆 | 2-3 | 6-7 | 中等 |
| 松弛柔和 | 1-2 | 7-8 | 慢动作，高 CFG 保持清晰 |
| 曲线展现 | 2-3 | 5-6 | 高风险，低 CFG 防变形 |

### 故障排查参数调整

| 问题 | 调整 |
|---|---|
| 肢体变形 | Motion ↓, CFG ↑ |
| 动作不明显 | Motion ↑, CFG ↓ |
| 面部变形 | Motion ↓, CFG ↑ |
| 服装粘连 | Motion ↓, CFG ↓ |
| 背景漂移 | Motion ↓ |
