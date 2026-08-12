# High-Density Choreography Engine

Use this reference after the user has selected a style, audio mode, and supported duration. It converts action-rich descriptions into continuous, beat-driven choreography for a 6-, 10-, or 15-second Grok Imagine 1.5 image-to-video clip.

## Contents

1. [Core model](#core-model)
2. [Duration profiles](#duration-profiles)
3. [Motion realism grammar](#motion-realism-grammar)
4. [Beat and pause grammar](#beat-and-pause-grammar)
5. [Style archetypes](#style-archetypes)
6. [Movement palette](#movement-palette)
7. [First-frame adaptations](#first-frame-adaptations)
8. [Camera binding](#camera-binding)
9. [Prompt assembly](#prompt-assembly)
10. [Validation checklist](#validation-checklist)

## Core model

Build the dance from five interacting layers rather than separate upper- and lower-body lists:

1. **Base groove:** continuous knee rebound, grounded weight exchange, and subtle shoulder response.
2. **Footwork path:** use the lower-body total from the selected duration profile.
3. **Gesture path:** use the upper-body total from the selected duration profile.
4. **Accent path:** at least two strong hits; use one freeze-restart event for standard styles or 2–3 sub-half-beat hit-and-release accents for 短视频热舞.
5. **Momentum path:** preparation, force, follow-through, balance recovery, and fabric settling.

Keep the base groove alive between named actions. Follow the selected duration's variation cadence, but never replace grounded continuity with random motion switching.

Use one recurring motif. Introduce it in the first phrase and reprise it once in the final phrase with a changed direction, hand level, speed, force, or body angle. This creates choreography rather than an exact loop.

### Short-form dance override

When the selected style is 短视频热舞, keep the duration profile's timestamps and action totals but override these default events:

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

All three durations keep the standard duration profile's action totals and word ranges. Never make the 6-second version a clipped 10-second prompt or make the 15-second version repeat the 10-second ending.

## Duration profiles

Select exactly one profile. Do not mix timestamp structures or action totals across durations.

| Duration | Phrases | Lower-body total | Upper-body total | Direction/angle total | Variation cadence | English length |
|---|---|---:|---:|---:|---|---:|
| 6s | `0–2`, `2–4`, `4–6` | 3–4 | 5–6 | 1–2 | every 1–1.5s | 150–220 words |
| 10s | `0–3`, `3–6`, `6–8`, `8–10` | 4–6 | 6–8 | 2 | every 1.25–2s | 190–270 words |
| 15s | `0–4`, `4–8`, `8–12`, `12–15` | 5–7 | 8–10 | 2–3 | every 1.5–2.5s | 230–330 words |

### 6-second profile

Keep the choreography dense but readable. Do not compress the 15-second sequence into frantic action switching.

Use an exact phrase budget: lower body `1 / 2 / 1`; upper body `2 / 2 / 1–2`. A turn, pivot, rebound, weight rock, hop, or changed step pattern counts toward the lower-body total. Each visible hand shape, arm path, shoulder accent, or head accent counts toward the upper-body total. Do not hide extra actions in compound verbs.

**0–2 seconds — establish groove and first hit**

- begin immediately with the base groove;
- use 1 lower-body change and 2 upper-body changes;
- introduce the motif;
- land the first synchronized hand-and-foot hit on a strong beat.

Shape: `starts immediately with [groove + step] while [gesture 1] changes into [gesture 2], landing the first synchronized hit on the strong beat`

**2–4 seconds — layer, feature, and freeze**

- use 1–2 lower-body changes and 2 upper-body changes;
- add 1–2 direction or body-angle changes;
- prepare and execute one compact style-appropriate feature move;
- add a quick off-beat accent within the layered movement;
- recover balance and strike the one-beat freeze near the end of the phrase.

Shape: `transitions into [layered step and gestures], loads weight into [compact feature], recovers balance, then hits a one-beat sharp freeze`

**4–6 seconds — restart, varied reprise, and settle**

- restart on the next beat with feet, knee rebound, and an opposing gesture together;
- use 1 lower-body change and 1–2 upper-body changes;
- reprise the opening motif with a visible variation;
- land the final strong-beat accent, hold half a beat, and settle naturally.

The restart and varied motif reprise must be one combined lower-body change. Do not add a toe tap, extra step pattern, or additional pivot in this final phrase.

Shape: `rebounds immediately into [restart], reprises the motif with [variation], lands the final accent, holds half a beat, and settles`

### 10-second profile

Use four compact phrases while preserving full preparation and recovery.

**0–3 seconds — establish groove and first hit**

- use 1–2 lower-body changes and 2 upper-body changes;
- introduce the motif and land the first synchronized strong-beat hit.

**3–6 seconds — travel and off-beat variation**

- use 1–2 lower-body changes and 2 upper-body changes;
- add the first direction change;
- layer an off-beat hand, shoulder, or head accent over the footwork.

**6–8 seconds — feature, freeze, and restart**

- use 1 lower-body change and 1–2 upper-body changes;
- add the second direction or angle change through a safe feature move;
- show preparation, execution, landing, and balance recovery;
- hit the one-beat freeze and restart all active layers on the next beat.

**8–10 seconds — varied reprise and settle**

- use 1 lower-body change and 1–2 upper-body changes;
- briefly accelerate either feet or hands;
- reprise the motif with a clear variation;
- land the final accent, hold half a beat, and settle naturally.

### 15-second profile

**0–4 seconds — establish groove and identity**

- begin immediately from the exact first frame;
- use 1–2 lower-body changes and 2 upper-body changes;
- introduce the motif and land the first synchronized strong-beat hit.

**4–8 seconds — travel and layer actions**

- use 2 lower-body changes and 2–3 upper-body changes;
- coordinate different upper- and lower-body rhythms;
- add an off-beat accent or double-time hand sequence.

**8–12 seconds — feature, freeze, and restart**

- prepare and execute one controlled half-turn, small hop, or style-specific feature move;
- keep the arms changing during the feature;
- recover balance, hit the one-beat freeze, then rebound on the next beat.

**12–15 seconds — accelerate, reprise, and settle**

- use 1–2 lower-body changes and 2–3 upper-body changes;
- briefly accelerate either feet or hands;
- reprise the motif with a clear variation;
- land the final accent, hold half a beat, and settle naturally.

For every duration, avoid a static pose before the first movement. The freeze is a choreographic accent, not a dead frame: the pose is sharp while breathing, expression, hair, and fabric remain physically alive.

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
- `a short musical break matches the one-beat sharp freeze`;
- `on the next beat, the feet restart, knees rebound, and the opposite hand gesture fires together`.

Do not describe unrelated dialogue, ambience, or cinematic sound effects that compete with the beat.

For 短视频热舞, use a punchy 128–132 BPM dance-pop/K-pop challenge beat. Omit the musical break. Bind 2–3 pose hits to kick/snare transients, each shorter than half a beat, and return immediately to the groove.

### Motion-only mode

Do not mention generated music, soundtrack, sound, kick, or snare. Use:

- `steady implied 4/4 pulse`;
- `on the strong beat`;
- `off-beat accent`;
- `one-beat sharp freeze`;
- `rebounds immediately on the next beat`.

For 短视频热舞, use `brief hit-and-release accent lasting less than half a beat` and state that the knee/hip pulse continues through the pose. Do not request a full freeze.

### Accent distribution

| Duration | First hit | Off-beat variation | Standard-style freeze/restart or short-form micro-hit | Final accent |
|---|---|---|---|---|
| 6s | within 0–2s | within 2–4s | freeze near the end of 2–4s; restart at the start of 4–6s | within 4–6s |
| 10s | within 0–3s | within 3–6s | within 6–8s | within 8–10s |
| 15s | within 0–4s | within 4–8s | within 8–12s | within 12–15s |

Do not write `keeps moving nonstop` because it conflicts with the planned freeze. Write `maintains the base groove between intentional beat accents`.

## Style archetypes

### Archetype defaults

| Archetype | Tempo guidance | Base groove | Motion quality | Feature move | Camera |
|---|---:|---|---|---|---|
| 弹性流行 | 112–124 BPM | springy knee bounce + light weight exchange | bouncy, quick, bright | light hop or clean half-turn | stable front wide |
| 沉稳锐利 | 100–116 BPM | grounded knee pulse + weighted steps | sharp, decisive, controlled | planted half-turn or stomp-rebound | stable front wide, optional slight low angle |
| 沉稳锐利（电音） | 122–128 BPM | compact pulse + precise foot taps | mechanical accents with physical recovery | step-turn-step or stop-start direction switch | stable front wide |
| 克制流动 | 114–124 BPM | strong active knee rebound + continuous dynamic weight transfer with pronounced hip drive and body rolls that create clear curves | energetic, polished, continuous high drive | dynamic half-turn or continuous body-roll feature with rebound | one slow front-to-3/4 arc allowed |
| 复古摇摆 | 108–116 BPM | side-to-side swing + shoulder-hip counter rhythm | buoyant, circular, relaxed | three-step turn | subtle side tracking |
| 松弛柔和 | 90–104 BPM | loose weight sway + soft knee pulse | relaxed but continuously dancing | small angle change, no explosive jump | stable front wide |
| 短视频律动 | 128–132 BPM | continuous knee bounce + side-to-side hip groove + shoulder response | playful, fast, elastic, hit-and-release | frontal wide stance, cross-step/knee lift, or feet-together rebound | completely locked front wide |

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
| 柔和节奏 | flowing side step, controlled transfer, toe point, half-turn | arm wave, open palms, wrist rotation, high-to-low sweep | calm and pleasant; still use full action totals |
| 短视频热舞 | wide stance, side-to-side rebound, alternating cross step, compact knee lift, feet-together bounce | camera point, open palm, wrist flick, cheek-level gesture, compact fists, overhead arm, two-hand center shapes | direct eye contact with changing playful expressions; micro-hits only, no full freeze or turn; strong early hook + loop-friendly final pose |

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
- keep the selected duration's upper-body total so the result remains dense;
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
- preserve the selected duration's upper-body total using shoulder/head changes where needed.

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

## Prompt assembly

Use this semantic order; write natural prose rather than headings if the result reads more smoothly:

1. exact first frame + selected duration + selected style;
2. music-sync or implied-pulse sentence;
3. base groove sentence (prefer concrete action grammar such as low-center bounce, continuous knee rebound, or grounded groove rather than vague “dancing”);
4. every timestamped phrase from the selected duration profile (bind upper/lower body and use precise terms from the Movement palette when the style matches);
5. physical realism + clothing response;
6. expression + camera;
7. preservation + failure prevention.

Use the selected duration's English range: 150–220 words for 6s, 190–270 for 10s, or 230–330 for 15s. Prefer one precise sentence per time segment. Avoid repeating the same global constraint in multiple places. For 短视频热舞, ensure the opening phrase contains a clear early hook and the final phrase ends near the opening energy/silhouette.

## Validation checklist

Before returning the final prompt, verify all items:

- [ ] Starts from the exact first frame and specifies one continuous take of the selected 6-, 10-, or 15-second duration.
- [ ] Uses the selected style, audio mode, and duration.
- [ ] Contains every timestamped phrase from exactly one matching duration profile.
- [ ] Maintains a base groove between intentional accents.
- [ ] Contains the selected profile's lower-body total: 3–4 for 6s, 4–6 for 10s, or 5–7 for 15s.
- [ ] Contains the selected profile's upper-body total: 5–6 for 6s, 6–8 for 10s, or 8–10 for 15s.
- [ ] Contains the selected profile's direction/angle total: 1–2 for 6s, 2 for 10s, or 2–3 for 15s.
- [ ] Falls within the selected English range: 150–220 words for 6s, 190–270 for 10s, or 230–330 for 15s.
- [ ] Counts turns, pivots, rebounds, rocks, and feature moves toward the lower-body total and counts every visible gesture state toward the upper-body total.
- [ ] For 6s, follows the exact per-phrase budgets and does not add a second lower-body action during 4–6s.
- [ ] Contains one safe feature move.
- [ ] Contains at least two beat hits.
- [ ] For standard styles, contains one one-beat freeze and explicit next-beat rebound/restart.
- [ ] For 短视频热舞, contains 2–3 sub-half-beat hit-and-release accents, continuous knee/hip groove, no full freeze, no turn-based feature, a locked camera, a strong distinctive action within the first 1–1.5 seconds, and a final pose close in energy/silhouette to the opening for better loop potential.
- [ ] Contains a varied motif reprise rather than an exact loop.
- [ ] Binds upper and lower body within every phrase.
- [ ] Describes preparation and recovery for turns, jumps, and sharp direction changes.
- [ ] Describes grounded feet, knee cushioning, momentum, and fabric response.
- [ ] Uses a stable source-compatible camera.
- [ ] Preserves identity, clothing, and background.
- [ ] Avoids unsafe anatomical emphasis and contradictory instructions.
