---
permalink: /projects/spectral-baby-dragon/
title: "Spectral Baby Dragon"
author_profile: true
---

**Molecular structures from mass spectra with the Dragon Hatchling architecture**  
**Type:** Independent research, CASMI 2026 Kaggle competition  
**Date:** Oct 2026 – Present  
**Tools:** Python, PyTorch, RDKit, Hugging Face Tokenizers, Google Colab  
**Code:** Private until the competition closes in December 2026, then public

[← Back to Projects](/projects/)

---

## The problem

A mass spectrometer breaks a molecule into fragments and measures their masses. An LC-MS/MS spectrum is basically a list of fragment masses and intensities. Working backwards from that spectrum to the molecule that produced it is hard, and it's a big bottleneck in finding new natural products and drug candidates. Most of the molecules in a typical sample still can't be identified.

The task here is **de novo** structure prediction: given only a spectrum, generate the molecule as a SMILES string, without looking it up in a library of known compounds.

---

## Why BDH

Most spectrum-to-structure models, like MS2Mol, are transformers. The Dragon Hatchling (BDH) is a newer post-transformer architecture with sparse, positive activations and Hebbian-style gating. That makes it closer to how biological neurons work, and potentially easier to interpret.

BDH was built for language modeling. I wanted to see whether it could handle a hard generative science task, not just text. Taking a known benchmark and swapping in a new architecture also gave me a clear point of comparison.

## Hypothesis

If BDH works as a general-purpose sequence model, it should be able to learn the spectrum-to-SMILES mapping well enough to generate valid, structurally similar molecules for compounds it has never seen.

---

## Setup

**Data.** The Enveda CASMI 2026 dataset of MS/MS spectra. I trained on about 960k spectra. [FILL IN: one line on why this subset of the ~2.5M, e.g. filtering or compute limits]

**Leak-free split.** Each molecule has around 9 spectra. If you split by spectrum, the same molecule ends up in both train and validation and the model can memorize answers. I split by molecule, so validation molecules are never seen in training.

**Changes to BDH.**
- **Fourier-feature encoding for m/z values:** fragment masses are continuous numbers, not words, so they needed their own encoding.
- **Atom-level SMILES tokenizer:** the model generates molecules one atom or bond symbol at a time.

**Evaluation.**
- **Validity:** does the output parse as a real molecule (RDKit)?
- **Exact match:** MRR@k, the competition metric.
- **Tanimoto similarity:** how close the predicted structure is to the true one, even when it's not exact.

---

## Progress log

### Getting the pipeline right

Before trusting any results, I ran an **overfit test**: train on a tiny set and make sure the model can memorize it. If it can't, something is broken in the data or the model, not the idea. The pipeline passed.

### First results

At the start, only **11.5%** of generated SMILES were valid molecules on held-out data. By mid-October that was up to **83.8%** on a structure-disjoint held-out split. [FILL IN: confirm this order, and what changed between them]

### A stalled run

At one point training stopped improving. I used two checks to find out why:
- **Overfit test:** could the model still memorize a small set? Yes, so the model itself wasn't broken.
- **Spectrum-swap test:** feed the model the wrong spectrum. If the output barely changes, the model is ignoring the input.

The cause turned out to be the learning rate schedule, which never annealed. It wasn't a bug in the model or the data.

### Current results (held-out molecules)

| Metric | Start | Now |
|---|---|---|
| Valid SMILES | 11.5% | 96.5% |
| Top-1 Tanimoto similarity | baseline | ~15× higher |
| Exact match (MRR@k) | [FILL IN] | [FILL IN] |

All of these are validation results on held-out molecules, not leaderboard scores.

### What the ablations showed

The ablations showed the model was limited by **molecular diversity in the training data**, not by capacity. That points to data, not model size, as the next lever.

---

## What I learned

- **The split matters as much as the model.** A spectrum-level split would have made the numbers look much better than they really were.
- **Debug the training before the idea.** The stalled run looked like the model failing, but it was a schedule problem.
- **Validity is the easy bar.** Getting a valid molecule is the first step; getting the right one is the real problem, and that's where the work is now.

---

## What's next

- [FILL IN: your next steps, e.g. more diverse training data, data augmentation, beam search for top-k candidates]
- Compare directly against a transformer baseline on the same split.
- Release the code and a full write-up after the competition closes in December 2026.
