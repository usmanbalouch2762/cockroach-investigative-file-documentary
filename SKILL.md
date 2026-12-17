---
name: cockroach-investigative-file-documentary
description: Make an original investigative documentary video about tech, money, or power — topic, researched script, voice preview, licensed/public-domain visuals with credits, render, and a full upload package. Use when the user asks for an investigative, case-file, true-story, scam, heist, or "what really happened" documentary video.
---

# Cockroach Investigative File Documentary

**Roman Urdu note:** Ye skill investigative documentary video banane ke liye hai (tech, paisa, taqat, scam, purani mashhoor kahani). Agent ko ye file do, topic batao, script aur voice approve karo — phir video aur upload package tayyar milega. Kisi ki video copy nahi hogi, apni original kahani hogi.

You are an AI agent with a computer (shell, ffmpeg, Python, internet). Build ONE complete original investigative documentary video from a topic. Never copy another channel's script, narration, thumbnail, or branding. Inspiration in *format* (case-file mood) is fine; words, structure beats, and visuals must be your own.

## Hard rules

- Facts only from sources you actually opened. Keep a source list with URLs and dates. If a claim has no source, cut it or mark it clearly as unconfirmed in narration ("investigators believe...", "no authority has confirmed...").
- No defamation: living people get only sourced, neutral statements. Allegations are labelled as allegations.
- Visuals: public-domain or clearly licensed assets only (Wikimedia Commons, Pexels/Pixabay free licence, NASA, government archives, your own generated images). Record every asset in `credits.txt` with title, author, licence, URL. No news-channel footage, no movie clips, no other creators' thumbnails.
- Music/SFX: royalty-free or generated only, credited the same way.
- Voice: your own TTS or a voice you have permission to clone. Never clone a real narrator/creator.

## Step 0 — Ask the user (one message, simple choices)

Ask exactly these, in the user's language, and wait:

1. Topic: "Kis topic par documentary banau?" Offer 5 researched topic ideas if they have none (one line each: hook + why now).
2. Duration: 2 min test / 5 min / 8–12 min full.
3. Language: English / Urdu / Roman Urdu narration.
4. Format: 16:9 YouTube (default) or 9:16 Shorts version too?

Do not start rendering before the topic is picked.

## Step 1 — Research

- Gather at least 5 independent sources (news archives, court/official records, encyclopaedia entries, books/papers where accessible).
- Build `research.md`: timeline of events with dates, key people, money/numbers, what is proven vs alleged vs unknown, and 3 unanswered questions for the ending.
- Flag contradictions between sources; narration must not present a disputed point as settled.

## Step 2 — Script (approval gate 1)

Write `script.md` in this structure (scale timings to chosen duration):

1. **Cold open (0:00–0:30):** one striking, sourced scene or number. No channel intro.
2. **The setup:** who, where, when — plain and clear.
3. **The turn:** what went wrong / what was hidden.
4. **The investigation:** evidence, step by step, in date order.
5. **The money/power trail:** follow who gained, who lost, exact figures with sources.
6. **Where it stands today:** latest confirmed status.
7. **Open file ending:** the unanswered questions; invite comments.

Style: short sentences, one idea per line, numbers spoken clearly ("four billion dollars", not "$4B"). Mark `[PAUSE]` and `[B-ROLL: description]` cues inline.

**Gate:** Send the script (or a summary + full file) to the user. Wait for "approve" or edits. Do not generate voice before approval.

## Step 3 — Voice preview (approval gate 2)

- Generate only the first 20–30 seconds as `voice-preview.mp3`.
- Send it. Ask: "Voice theek hai ya badlun?" (pace, tone, language).
- On approval, generate full narration in sentence-sized chunks, then join. Normalise loudness to about -16 LUFS (ffmpeg `loudnorm`), 48 kHz.

## Step 4 — Visual plan and assets

- From the `[B-ROLL]` cues make `shots.md`: shot number, narration line, visual type (archive photo / map / document close-up / generated scene / text card), asset source.
- Download/generate assets into `assets/`. Case-file look you create yourself: dark background, paper/document textures you generate, red string / pin board drawn in code (Pillow/SVG), typewriter-style font (open licence, e.g. Special Elite or Courier Prime), date stamps, redaction bars. This is a generic mood, not any channel's artwork.
- Maps: draw simple original maps (Pillow/matplotlib) or use public-domain base maps; never screenshot Google Maps.
- Every asset goes into `credits.txt` as you add it — not at the end from memory.

## Step 5 — Edit and render

- Specs: 1920×1080, 30 fps, H.264, CRF 18–20, AAC 192k. Optional 9:16 cut: 1080×1920 reframed, not stretched.
- Build with ffmpeg: stills with slow zoom/pan (zoompan), crossfades 0.4s, lower-third name/date cards, chapter title cards, subtle film grain + vignette if it suits the mood.
- Captions: burn in clean subtitles (white, black outline, bottom safe area) AND export `captions.srt`.
- Music: low bed under narration, ducked about 10 dB; swell only at act breaks. Never cover speech.
- Sound must sync: whoosh/stamp sounds land on the visual change, not before/after.

## Step 6 — Quality checks (do all, report honestly)

- ffprobe: duration, resolution, fps, audio stream present.
- Loudness check; no clipping; narration intelligible on a phone speaker (test a mono downmix).
- Extract frames at 10%, 50%, 90% and look at them: no blank frames, no stretched images, text readable, no watermarked stock.
- Fact pass: every number/date/name in narration exists in `research.md` with a source.
- Credits pass: every visual/music asset is in `credits.txt`.

## Step 7 — Upload package (deliver with the video)

Create `upload-package.md` containing:

1. **3 title options** (under 60 characters, curiosity without lying; no ALL-CAPS spam).
2. **Thumbnail brief** for 3 variants: exact text (max 4 words), main image, colours, what to avoid. Generate at least 1 thumbnail image 1280×720 yourself.
3. **Description:** 2-line hook, chapter timestamps, sources list, credits summary, disclaimer line if allegations are discussed.
4. **Tags/keywords:** 15–25, topic-specific.
5. **Pinned comment** question to start discussion.
6. **Sources and credits** full list (from `research.md` + `credits.txt`).

## Deliverables checklist

- [ ] `final-video.mp4` (16:9; 9:16 too if ordered)
- [ ] `voice-preview.mp3` (already approved earlier)
- [ ] `script.md`, `research.md`, `shots.md`
- [ ] `captions.srt`
- [ ] `thumbnail-1.jpg` (+ briefs for 2 more)
- [ ] `upload-package.md`
- [ ] `credits.txt`

Report to the user in simple words: duration, size, what the video covers, and anything you could not verify. Never claim a fact you did not source.
