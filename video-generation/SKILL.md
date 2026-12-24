---
name: video-generation
description: Storyboard-first AI video generation with locked continuity. Asset passports, shot cards, reused cameras, continuity payoffs, stress-test gate, frame verification before delivery. Use for multi-scene or reference-photo based generated video.
---

# Video Generation

Use this skill whenever the user asks for a generated video, especially multi-scene, reference-photo based, or family/house videos. HyperFrames-shaped discipline, but for AI video generation: the model has no memory between generations, so continuity is our job, written down before anything generates.

Built 24 Dec 2026 from GitHub research: ideas adapted in own words from machina-exm/film-studio-skills (no licence, ideas only, no copied text), structure adapted from realyoking/Better-Muse-Video-Generate-Skill (MIT), camera/grading vocabulary mined from Rylaispirit/cinematic-video-prompt-skill (MIT). Hard lessons from a real secret-camera Santa family video are baked in below.

## When to use / when to ask

- Concrete scene and action already described: generate straight away. Do not interrogate.
- Vague or broad request (mood, topic, one photo, no scene): ask 1-2 quick questions, or present a prepared storyboard with options before heavy generation. Generation is slow and expensive, direction first.
- Multi-scene or reference-based: always storyboard first, even if brief. Show the user the shot list when direction is unclear, get the nod, then generate.
- Likeness videos of a real person: feed every reference, never text alone, check frames before claiming likeness.

## Workflow

### 1. Brief
- Lock: purpose, audience (kids? family? public?), duration feel, aspect (portrait for phone/family, landscape for TV/YouTube), tone, audio (ambience, dialogue, music, silence).
- Family/kid videos: friendly, never scary, unless the user says otherwise. Say so in every prompt.
- Note what must NOT appear: people, brands, text, rooms that don't exist.

### 2. Asset passports (locked truth)
One passport per character, location, and hero prop. Written once, copied verbatim into every generation prompt that uses it. Never paraphrase a passport between shots, paraphrase is drift.

Passport contents:
- Character: age, face, hair/beard, build, outfit with colours, distinguishing items, temperament. Example shape: "proper Santa: older kind face, long white beard, red suit white fur trim, black belt gold buckle".
- Location: strictly from reference images. List locked details verbatim: room layout, furniture, colours, fixed objects. "Same house strictly" means list what makes it that house, not just say same house.
- Prop/continuity object: exact appearance and where it starts, moves, and ends.
- End state: if the user supplies end-result reference photos, that is the locked final frame. Work backwards from it. Final shot settles on it.

Reference board: collect every reference photo the user supplied, label each (roof, driveway, hallway, wide living, end result). Feed the relevant references on every attempt, keep the set stable across retries so versions compare cleanly.

### 3. Storyboard / shot cards
Storyboard properly. Not scene-to-next-scene-to-next. A story with callbacks:
- Reuse the same scene/camera multiple times: arrive, leave, return. Cut back and forth like real footage.
- Continuity objects must pay off. If a carrot is picked up indoors, it gets fed to the reindeer outdoors. Track every hero prop from first appearance to payoff. Nothing planted goes unused, nothing appears from nowhere.
- Small beats beat big moves: near-drop caught, dog lifts head then settles, elf shushed. One clear action per shot.
- Chronology clean: timestamps/labels in order if used, no time travel.

Shot card per shot:
| Field | Content |
|---|---|
| Shot | Number and camera name (Driveway cam) |
| Timing | Approx seconds, story time if labelled |
| Camera | Placement, height, angle, movement (see vocabulary) |
| Subjects | Who, with passport names |
| Action | One beat, start state to end state |
| Continuity in/out | Props, clothing, positions carried from previous shot, handed to next |
| References | Which reference photos feed this shot |
| Audio | Ambience, bells, footsteps, dialogue, silence |

### 4. Stress-test gate (before generating)
Check the storyboard against itself before spending generation:
- Every passport detail consistent across shot cards, copied verbatim.
- Every continuity object has a payoff shot.
- Camera placement specified per shot. No default eye-level cinematic. If the brief says high wall-mounted looking down, every shot says so.
- Subjects' awareness of camera specified. Default for secret-camera: they do not know it is there. No eye contact, winks, waves, thumbs up, or posing, unless the user asks for a deliberate exception (e.g. one wink at the very end as he leaves). Exceptions are singular and placed.
- End state matches end-result references.
- Feedback log checked: every prior user feedback point for this project is satisfied in the new storyboard. Never regress an agreed element.

### 5. Generation
Use whatever video generation tool is available (Veo, Sora, Runway, Kling, Higgsfield, or an agent's built-in video tool).
- Keep one project/thread per video. Revisions update the same project, including after delivery. Never start a new project for a revision.
- Pass reference images (location, characters, end result, prior approved stills) on every attempt. Relevant set per brief, stable across retries.
- Brief in detail: passports verbatim, shot cards/storyboard, camera placement, awareness rule, tone, negatives (no extra people, no morphing, no extra limbs, no text overlays unless clean labels asked for), audio direction.
- Send each new direction as its own update promptly, do not batch silently or wait.
- One clear action per shot in the brief. Models fail on compound action, morphing faces, hands, and text. Keep hands simple, text minimal.

### 6. Assembly
- Generated clips chain in storyboard order. Reused cameras keep identical placement/angle so cuts read as same camera.
- Labels/timestamps only if clean and chronological. Garbled text means drop labels.
- Audio: quiet ambience under action, no dialogue unless briefed, no sudden loud sounds in kid videos.

### 7. Verification (never skip)
- Read frames from the finished video back visually before delivering. Check every shot against its card.
- Check: faces stable and friendly, limbs/hands sane, no morphing, location matches references, passports held (same character, same house, same props), continuity payoffs present, camera placement as briefed, no unbriefed camera acknowledgment, text clean or absent, end state matches end-result photos.
- Missing or failed scene: call it a draft, say exactly which scene is missing/wrong, offer the fix. Never present a partial cut as finished.
- Check against the project feedback log, point by point, before the user sees it.

### 8. Delivery
- Deliver the playable MP4. State duration, sequence in one breath, anything missing.
- Draft vs final are different states, label honestly.
- Nothing publishes/posts without the user's explicit go.

## HyperFrames assembly / overlays

HyperFrames (heygen-com/hyperframes, Apache-2.0) renders HTML/CSS/JS to MP4 deterministically. Use it for everything generation garbles: camera labels, timestamps, Live/watermark pills, captions, end cards, lower thirds, credits. Generate footage with the video model, add overlays with HyperFrames, composite with ffmpeg. Never ask the video model to render text overlays.

- Install: `npm install --save-exact hyperframes` (pin a version), Node >=22.19, ffmpeg required. Local render needs no account or API key.
- Init: `hyperframes init <name> --example blank --non-interactive --skip-skills --resolution square|portrait|landscape`
- Render: `hyperframes render <project> -o out.mp4 -f 24 -q draft -w 1` (set HYPERFRAMES_BROWSER_PATH if Chrome is not found, TMPDIR to a roomy disk, HYPERFRAMES_NO_UPDATE_CHECK=1 to silence update checks).
- Alpha overlays: `--format mov` (ProRes 4444) or webm, then ffmpeg overlay onto the generated clip.
- Compositions: timed elements need `data-start` + duration + `class="clip"`, one paused GSAP timeline on `window.__timelines`, deterministic only (no Date.now/Math.random/network). Run `hyperframes check` after edits, snapshot frames and read them before rendering.
- Prefer open-source local tools (ffmpeg, HyperFrames) over paid connectors for assembly.

## Local bundle tools: captions, reference breakdown, assembly

Open-source local tools cover the deterministic work around generation. No paid connectors, accounts or API keys needed. Pin versions and record licences/paths in a tools manifest; check it before quoting a version.

### Captions: faster-whisper
- Transcribe the finished cut (or voiceover) locally with faster-whisper, word timestamps on. First run may download the model; after that it runs offline and nothing leaves the machine.
- Output SRT/VTT for sidecar captions, or timed words fed into a HyperFrames caption composition for burned-in captions. Burned-in for phone/family sharing, sidecar for YouTube/TV.
- Verify: read the transcript against the audio, fix names and child speech by hand, check caption timing on frames. Whisper invents words over music/silence; drop hallucinated lines, never ship unchecked captions.
- Family videos: large clean captions, high contrast, bottom safe area, no more than two lines. Captions are overlays, so HyperFrames renders them, never the video model.

### Reference breakdown: yt-dlp
- When the user drops a reference video link, pull it locally with yt-dlp for breakdown only: metadata, chapters, subtitles/transcript, and frames/contact sheet via ffmpeg. Study pacing, shot lengths, camera grammar, grade and caption style, then write findings into the storyboard/shot cards in your own words.
- Reference only. Do not re-upload, repost or pass off downloaded footage as generated; copyright and platform terms still apply. Prefer subtitles/metadata/frames over full downloads where that answers the question; keep downloads in the project folder and delete them when the project closes.
- yt-dlp needs no account for public videos. Never hand it the user's cookies or credentials; if a video needs login, ask for the file instead.

### Assembly: ffmpeg + HyperFrames
- ffmpeg is the mux/cut/grade layer: trim and concat generated clips in storyboard order, normalise fps/resolution/audio loudness, extract verification frames and contact sheets, composite HyperFrames alpha overlays (MOV/WebM) onto footage, burn or mux captions, final encode (H.264 MP4, faststart for phone sharing).
- HyperFrames is the text/graphics layer (labels, timestamps, Live pills, captions, end cards). Division of labour: the model makes footage, HyperFrames makes text, ffmpeg joins and encodes. Never ask the model to render text, never hand-edit timestamps frame by frame.
- Verify the assembled file, not the parts: ffprobe duration/streams, frame contact sheet read visually, captions checked on frames, audio listened to or transcript-checked, end state matches references. Label it a draft if any shot is missing or wrong.

## Prompt formula

Per shot, in this order:
`[camera placement + angle + movement] + [subjects with passport verbatim] + [one action, start to end] + [location passport verbatim] + [lighting/grading] + [tone] + [negatives] + [audio]`

Example shape: "Fixed high corner wall-mounted security camera looking down into the tiled hallway. Proper Santa [passport] tiptoes past framed photo collages carrying his sack, elf behind nearly drops a present, Santa catches it, finger to lips at the elf. Same hallway strictly [passport]. Night, dim warm practical light, security-camera exposure. Friendly, magical, not scary. No eye contact with camera, no morphing, no extra limbs, no text. Quiet footsteps, faint sleigh bells."

## Camera / grading vocabulary (compact)

| Need | Say |
|---|---|
| Security cam | fixed high corner wall-mounted camera looking down, wide field of view, subjects below lens, floor layout readable, no movement |
| Secret/observed | subjects unaware of camera, natural behaviour, no eye contact with lens |
| Establishing | wide shot, full location readable, slow or no movement |
| Intimate | medium shot at subject height, shallow depth, warm practical light |
| Night interior | dim warm practicals, tree/string lights glowing, soft shadows, realistic night exposure, no daylight |
| Night exterior | moonlight plus warm window spill, deep blue shadows, porch light pool |
| Magical | soft glow, gentle sparkle/chime accents, warm highlights, never horror contrast |
| Grading, family | warm, clean, true colours, gentle contrast |
| Grading, CCTV | slightly desaturated, mild noise, timestamp label top corner if clean |
| Movement | locked off / slow push in / gentle pan following action. No handheld unless briefed, no cinematic tracking in security footage |

Avoid: eye-level default, dramatic low angles for kids, horror lighting, fast cuts in gentle stories, close-ups that invite face morphing.

## Continuity checklist

- [ ] Passports copied verbatim into every prompt
- [ ] Same character face/outfit/age every shot
- [ ] Same location layout/furniture/colours every shot
- [ ] Hero props tracked start to payoff
- [ ] Reused cameras identical placement/angle
- [ ] Timestamps/labels chronological and clean
- [ ] Camera awareness rule held, exceptions singular and placed
- [ ] End state matches end-result references
- [ ] Feedback log checked, no regressed elements
- [ ] Frames visually verified before delivery

## Common failures

- Drift: face, outfit, house, or props change between shots. Fix: passports verbatim, references every attempt, fewer compound actions.
- Scene-to-scene slideshow: no callbacks, no payoff. Fix: storyboard with reused cameras and planted objects.
- Subjects performing for camera when they should not know it exists. Fix: awareness rule in every shot card.
- Wrong camera grammar: eye-level cinematic when wall-mounted security was briefed. Fix: placement on every shot card, stress-test gate.
- Morphing hands/faces, extra limbs, garbled text. Fix: simpler action, wider shots, drop text, regenerate that shot only, as an update to the same project.
- End state invented instead of matching the user's end-result photos. Fix: lock final frame first, work backwards.
- Delivering unverified. Fix: frame check, draft label if incomplete.

## Feedback log gate

Per project, log every user feedback point (storyboard, continuity payoff, no camera awareness, high cameras, one end wink). Check each new cut against all prior feedback before showing them. The user must not have to repeat feedback. Locked elements stay locked, rework only what he flags.

## Storyboard + review gate
- Before generating fix/remaining clips, run named review lenses: visual/camera, continuity/feedback-log, story beats. Independent first, group back, challenge, lock shot cards in the project folder.
- After edit, same lenses review frame-by-frame against storyboard and feedback log before the user sees it. Fix findings first; name reviewers, catches, fixes in delivery. A generation limit blocking a fix means draft, list exactly what remains.
- Every improvement/lesson from a project is written back into this skill same day.

## Real security-camera references
- If the user supplies real camera screenshots, they lock BOTH grade and camera positions. Copy the mounted position and view direction exactly; a shot from the opposite end is wrong even if the location matches, grade cannot fix orientation, regenerate.
- Outdoors at night = infrared night vision: black and white, grain, high contrast, foliage glowing pale, fisheye edges, IR falloff, motion blur. No colour, no cinematic grading.
- Indoors with lights on = colour surveillance: high corner wide, slight fisheye, flat exposure, mild grain/compression. Not cinematic, not eye-level, not shallow depth.
- Overlay in edit, not generation: Live pill, camera-brand watermark, clean label/timestamp. Cover burned-in old labels before overlaying. Brighten IR grade so subjects read; check a contact sheet shot by shot.
- Route story through real cameras for callbacks only where story stays clear, do not bloat.

## Present/prop ownership continuity
- Track who brought what: e.g. a character leaves only one wrapping style, other presents were already there. Audit every shot for stray wrong wrapping in hands, bags, vehicles; trim or regenerate offenders.
- Stockings/containers must visibly change state on camera if filling is briefed: flat/empty at start, plumper at end, action shown not implied.
