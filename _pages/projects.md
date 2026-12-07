---
permalink: /projects/
title: "Projects"
author_profile: true
---

## Spectral Baby Dragon

**Molecular structures from mass spectra**  
**Type:** Independent research, CASMI 2026 Kaggle competition  
**Date:** Oct 2026 – Present  
**Tools:** Python, PyTorch, RDKit  
**Code:** Private until the competition closes in December 2026, then public

The Dragon Hatchling (BDH) architecture was built for language modeling. I adapted it to read LC-MS/MS spectra and generate the molecule that produced them as a SMILES string, adding a Fourier-feature encoding for m/z values and an atom-level SMILES tokenizer.

- Built the data pipeline over about 960k spectra and split train and validation by molecule, not by spectrum. Each molecule has around 9 spectra, so a spectrum-level split would leak answers into validation.
- Evaluation follows the competition metric (MRR@k on exact structure match) plus Tanimoto similarity. On held-out molecules, valid SMILES went from 11.5% to 96.5% and top-1 similarity went up about 15×.
- When a training run stalled, I used overfit and spectrum-swap tests to trace it to a learning rate schedule that never annealed, not a bug. Ablations showed the model was limited by molecular diversity in the data, not by capacity.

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
**Date:** Mar 2025 – Jan 2026  
**Tools:** Python, PyTorch, OpenAI Whisper, HuggingFace MarianMT, Coqui XTTS v2, ffmpeg, yt-dlp  
**Code:** [github.com/AL-JR/laila](https://github.com/AL-JR/laila)

Give Laila a YouTube link or a local video and it gives back the same video dubbed into another language, in the original speaker's voice.

- Pipeline: download (yt-dlp) → extract audio (ffmpeg) → transcribe (Whisper) → translate (MarianMT, English to Spanish) → clone the voice and synthesize speech (XTTS v2) → merge back into an .mp4.
- Voice cloning keeps the speaker sounding like themselves in the target language instead of a generic TTS voice.

---

## Biomedical Paper Summarizer

**Where AudiPaper started**  
**Type:** Personal project  
**Date:** 2026  
**Tools:** Python, Streamlit, Claude API  
**Code:** [github.com/AL-JR/biomedical-paper-summarizer](https://github.com/AL-JR/biomedical-paper-summarizer)

A Streamlit app that takes a full biomedical paper and uses Claude to pull out the parts a researcher or clinician actually needs: objectives, methods, key findings, drug targets, and limitations.

Building it showed me that the hard part was getting a paper into a form people could take in quickly. That idea became [AudiPaper](/projects/audipaper/), which uses the same Claude-based restructuring step and turns the result into audio.
