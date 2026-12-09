---
permalink: /projects/
title: "Projects"
author_profile: true
sidebar:
  nav: "projects"
---

## Spectral Baby Dragon

**Molecular structures from mass spectra**  
**Type:** Independent research, CASMI 2026 Kaggle competition  
**Date:** Oct 2026 – Present  
**Tools:** Python, PyTorch, RDKit  
**Code:** Private until the competition closes on December 14, 2026, then public

The Dragon Hatchling (BDH) architecture was built for language modeling. I adapted it to read LC-MS/MS spectra and generate the molecule that produced them as a SMILES string, with a Fourier-feature encoding for fragment masses, an atom-level SMILES tokenizer, and later a BDH encoder–decoder.

- Trained on the CASMI 2026 data (about 2.4M spectra from 275k molecules), split by molecule so the ~9 spectra per molecule can't leak answers into validation, plus a harder split of 500 molecules with no close training neighbor.
- On 200 held-out molecules, valid SMILES went from 11.5% to about 97%, top-1 Tanimoto similarity from 0.014 to 0.293, and the exact structure now shows up in the top 10 for 11 of 200.
- When an early run looked stuck, overfit and spectrum-swap tests showed the model and pipeline worked. The real causes were too little data seen and a learning rate that never annealed. A 4× smaller model that saw 4× more data fixed it.
- Ran a same-size transformer control through the identical pipeline. BDH matched it on familiar chemistry but trailed on novel chemistry, at about 8× the training cost.

All numbers are held-out validation results, not leaderboard scores.

**[Read the full write-up: purpose, hypothesis, and progress →](/projects/spectral-baby-dragon/)**

---

## AudiPaper

**Research paper PDF to narrated audiobook**  
**Type:** Personal project, full stack  
**Date:** 2026  
**Tools:** Python, FastAPI, PyMuPDF, Claude API, Coqui XTTS v2, ffmpeg, HTML/JS  
**Code:** Repository coming soon

Research papers aren't written to be listened to. AudiPaper extracts the text from a PDF, has Claude rewrite it into listenable chapters, and narrates each chapter with Coqui XTTS v2.

- Voice options: a default voice, or clone one by recording or uploading a short sample.
- Each chapter is synthesized separately and cached, so it doesn't get regenerated.
- Browser player with chapter navigation, plus M4B export with chapter markers through ffmpeg.
- Users bring their own Anthropic API key per session.
- A rebuild fixed blocking calls in the async server, added a lock around the shared TTS model, and added session cleanup so old audio doesn't pile up.

**[Read the full story: from paper summarizer to audiobook →](/projects/audipaper/)**

---

## Laila

**AI video dubbing and voice cloning pipeline**  
**Type:** Personal project  
**Date:** Mar 2025 – May 2026  
**Tools:** Python, PyTorch, OpenAI Whisper, HuggingFace MarianMT, Coqui XTTS v2, Demucs, pyannote.audio, ffmpeg, yt-dlp  
**Code:** [github.com/AL-JR/laila](https://github.com/AL-JR/laila)

Give Laila a YouTube link or a local video and it gives back the same video dubbed into Spanish, in the original speaker's voice, with the background music kept.

- Pipeline: separate vocals from background (Demucs) → transcribe into timed segments (Whisper) → translate each segment (MarianMT) → clone the voice and synthesize each line (XTTS v2) → time-stretch each clip to its original window → rebuild the timeline, mix the background back in, and merge into the video.
- Builds the voice reference automatically from the speaker's longest clean segments instead of a hand-picked clip.
- Multi-speaker mode: diarization with pyannote.audio, a cloned voice per speaker, and overlap handling when people talk over each other.

**[Read the full story: from one long voiceover to a synced, multi-speaker dub →](/projects/laila/)**

---

## Biomedical Paper Summarizer

**Where AudiPaper started**  
**Type:** Personal project  
**Date:** 2026  
**Tools:** Python, Streamlit, Claude API  
**Code:** [github.com/AL-JR/biomedical-paper-summarizer](https://github.com/AL-JR/biomedical-paper-summarizer)

A Streamlit app that takes a full biomedical paper and uses Claude to pull out the parts a researcher or clinician actually needs: objectives, methods, key findings, drug targets, and limitations.

Building it showed me that the hard part was getting a paper into a form people could take in quickly. That idea became [AudiPaper](/projects/audipaper/), which uses the same Claude-based restructuring step and turns the result into audio.
