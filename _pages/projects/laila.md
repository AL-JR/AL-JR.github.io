---
permalink: /projects/laila/
title: "Laila"
author_profile: true
sidebar:
  nav: "projects"
---

**Automated video dubbing with voice cloning**  
**Type:** Personal project  
**Date:** Mar 2025 – May 2026  
**Tools:** Python, PyTorch, OpenAI Whisper, HuggingFace MarianMT, Coqui XTTS v2, Demucs, pyannote.audio, ffmpeg, yt-dlp  
**Code:** [github.com/AL-JR/laila](https://github.com/AL-JR/laila)

---

## What it does

Give Laila an English video, either a YouTube link or a local file, and it gives back the same video in Spanish. The new voice is a clone of the original speaker, and the original background music and sound stay in.

---

## How it evolved

Laila came together in three bursts of work.

### March 2025: the first prototype

The first version came together in about a week. Audio extraction, Whisper transcription and translation worked on day one, and I added TTS with voice cloning the same night.

Voice cloning didn't hold up. Long transcripts ran into the TTS model's character limit, so I dropped cloning for a default voice, split long text into chunks, and spent the rest of the month trying to get cloning working again within that limit.

### January 2026: making it complete

When I came back to it, the pipeline produced translated audio but never put it back into the video, and the code had broken encoding. I fixed both and added the video merge, so it went from a video in to a dubbed video out.

It still worked on the whole video at once:

```
video -> audio -> Whisper transcript -> translate everything -> one long TTS file -> merge
```

And it still wasn't really a dub:
- **No sync.** The Spanish audio was one long file, so it drifted away from the speaker's mouth almost right away.
- **Music got lost.** The new audio replaced the whole soundtrack, background included.
- **Picking the voice sample by hand.** I had to watch the video, find a clean 5–6 second clip, and type in the timestamp.
- **Mismatched models.** The main script checked speaker IDs for one TTS model (YourTTS) while the voice code used another (XTTS v2), and the two handle voices in completely different ways. I standardized on XTTS v2, which clones from a reference clip.

### May 2026: the overhaul

Over two days I rebuilt the pipeline around timing, isolated vocals and multiple speakers. I also briefly switched the voice model to F5-TTS, then went back to XTTS v2 because it handles cross-lingual cloning: an English voice sample in, natural Spanish out in the same voice.

#### Segment by segment

The new pipeline works from Whisper's timed segments, so every line of speech is handled on its own:

1. **Separate the vocals** from the background with Demucs before anything else. Whisper gets cleaner input (less hallucinating on music), and the background track is saved to mix back in at the end.
2. **Transcribe** the clean vocals with Whisper into segments with start and end times.
3. **Translate** each segment with MarianMT (English to Spanish).
4. **Build the voice reference automatically**: take the longest clean segments from the vocals track and join them, up to about 30 seconds. XTTS clones much better from a longer, cleaner sample than from a short clip.
5. **Synthesize** each translated segment with XTTS v2, which does cross-lingual cloning: an English voice sample in, Spanish speech out in that voice.
6. **Time-stretch** each clip to fit its original window. Spanish usually runs longer than English, so each clip gets sped up or slowed down with ffmpeg to land where the original line did.
7. **Compose the timeline**: place every clip at its original timestamp over silence, then mix in the saved background track.
8. **Merge** the new audio into the original video without re-encoding the picture.

#### More than one speaker

This is the newest part of the pipeline. A single cloned voice falls apart in interviews or conversations, since everyone ends up sounding like the same person. So I added a multi-speaker mode:
- **Speaker diarization** with pyannote.audio finds who speaks when.
- **Speaker assignment:** each Whisper segment gets the speaker whose turns overlap it the most.
- **A voice reference per speaker,** built from that speaker's own longest segments.
- **Overlap resolution:** when two people talk over each other, the longer segment keeps its time and the shorter one is trimmed, or dropped if less than 0.3 seconds is left. Otherwise two dubbed voices would play on top of each other.

---

## Problems I had to solve

- **Clips that won't fit.** Some Spanish lines come out much longer than the English they replace. Speeding them up past about 1.8× sounds unnatural, so above that limit Laila keeps the clip's natural length instead of forcing it into the window. Clips that would need slowing below 0.5× are clamped. ffmpeg's `atempo` filter only handles 0.5× to 2× in one step, so bigger changes are chained.
- **Translation limits.** MarianMT has a hard token limit. Long text gets split at sentence boundaries, and a sentence that's too long on its own gets split by words.
- **Getting the environment to work.** Coqui TTS doesn't support Python 3.12 or newer, so the project runs in a Python 3.11 environment. A version mismatch between the XTTS checkpoint and the library also had to be patched before the model would load.
- **YouTube downloads breaking.** Some videos fail to download because of changes on YouTube's side, so local files work as a fallback.

---

## Performance

On CPU only, with no GPU:

| Step | Time for a 60-second video |
|---|---|
| Demucs vocal separation | ~2–3 min |
| Whisper transcription | ~1 min |
| Translation | ~5 s |
| XTTS v2 synthesis | ~7–10 s per segment |
| Timeline and mix | ~5 s |

About **10–15 minutes** total for a 60-second video. Voice synthesis is the slow part, and a GPU would bring it under a second per segment.

---

## What I learned

- **Sync is the product.** Translating and cloning a voice was the easy part. What makes it sound like a dub instead of a voiceover is handling each line on its own and fitting it back into its original timing.
- **Clean input fixes downstream problems.** Separating vocals first made transcription better, made voice samples cleaner, and saved the background audio, all from one step.
- **Speech models are picky about their inputs.** XTTS quality depends a lot on the reference clip, so choosing it automatically mattered more than any setting.

---

## What's next

- **A command line interface,** instead of settings at the top of the script.
- **Subtitle export (.srt):** the timed segments are already there after transcription.
- **More language pairs:** MarianMT has many, so it's mostly a one-line change.
- **GPU support** for much faster synthesis.
