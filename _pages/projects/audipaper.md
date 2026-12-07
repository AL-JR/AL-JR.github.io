---
permalink: /projects/audipaper/
title: "AudiPaper"
author_profile: true
---

**Research paper PDF to narrated audiobook**  
**Date:** 2026  
**Tools:** Python, FastAPI, PyMuPDF, Claude API, Coqui XTTS v2, ffmpeg, HTML/JS  
**Code:** Repository coming soon

[← Back to Projects](/projects/)

---

## Why I built it

AudiPaper didn't start as an audiobook app. It started as the [Biomedical Paper Summarizer](https://github.com/AL-JR/biomedical-paper-summarizer), a Streamlit app where you upload a paper and Claude pulls out the parts that matter: objectives, methods, key findings, drug targets, and limitations.

The summarizer worked, but it didn't fix my actual problem. I was driving constantly for work, and that's time I couldn't spend reading papers. A summary still has to be read. What I wanted was to put a paper on like a podcast and listen to the whole thing while I drove.

That's where AudiPaper came from: take any research paper and turn it into something you can listen to, with chapters you can skip between like a real audiobook.

---

## How it evolved

### 1. The summarizer

A Streamlit app built on the Claude API. It taught me the part that ended up mattering most: an LLM is good at restructuring a dense paper into something easier to take in. AudiPaper keeps that step at its core.

### 2. A browser-only player

My first attempt ran entirely in the browser using the device's built-in voices. Parsing PDFs in the browser kept running into walls, so to prove the idea I built one version around a single paper (the Chain-of-Thought prompting paper from Google Research). Its text was split into 11 chapters and baked into the page.

That version worked. You could press play, jump between chapters, and change the speed. It proved that listening to a paper chapter by chapter was actually useful.

### 3. Trying to make it work for any paper without an LLM

Next I tried to handle any PDF with a rule-based parser: regex, known section names, and font-size heuristics to find headings. The results were bad. One paper came out as about 300 "chapters," with formulas and header fragments mistaken for section titles.

That was the lesson: figuring out reading order and section boundaries in a real paper takes reasoning, not pattern matching. So the LLM step came back.

### 4. The full version

I rebuilt it as a real app:

- **FastAPI backend.** PyMuPDF extracts the text from the uploaded PDF.
- **Claude rewrites the paper for listening.** It splits the paper into chapters and sections, and strips out things that sound wrong out loud, like "[1]" citations and "see Figure 3."
- **Coqui XTTS v2 narrates it.** You can use a default voice, record your own in the browser, or upload a reference clip, and XTTS clones it.
- **Per-chapter synthesis with caching.** Each chapter is generated separately and saved, and the sidebar shows which ones are ready.
- **M4B export.** ffmpeg combines the chapters into a single audiobook file with chapter markers, so it works in any audiobook player.
- **Bring your own key.** Users paste their own Anthropic API key for the session.

### 5. The rebuild

The first full version worked, but it fell apart under real use. In a backend rebuild I fixed:

- **Async blocking:** PDF extraction and speech synthesis were blocking the server's event loop and freezing every other request. That work now runs off the event loop.
- **Shared model access:** concurrent requests could hit the XTTS model at the same time, so I put a lock around it.
- **Session cleanup:** generated audio was piling up on disk, so old sessions now get cleaned up.

---

## How it works

```
PDF upload
  -> PyMuPDF text extraction
  -> Claude: rewrite into chapters for listening (JSON)
  -> Coqui XTTS v2: narration per chapter, in the chosen voice (cached)
  -> Browser player with chapter navigation
  -> ffmpeg: combine into M4B with chapter markers
```

---

## What I learned

- **Rules weren't enough for structure, and an LLM was.** The rule-based parser failure is the main reason the Claude step exists.
- **The slow part was the voice, not the LLM.** Speech synthesis dominates the runtime, which is why per-chapter caching mattered. [FILL IN: your measured time per chapter on your machine, if you have it]
- **A demo isn't a product.** Everything in the rebuild came from actually using it, not from the first build.

---

## What's next

- **Real transcript sync.** XTTS v2 doesn't return word timings, so the transcript can't follow the audio word by word yet. The plan is to add forced alignment.
- **Public repo** with a demo GIF and setup guide.
- **Hosted demo** on Hugging Face Spaces.
