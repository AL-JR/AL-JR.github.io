---
permalink: /projects/spectral-baby-dragon/
title: "Spectral Baby Dragon"
author_profile: true
---

**Molecular structures from mass spectra with the Dragon Hatchling architecture**  
**Type:** Independent research, CASMI 2026 Kaggle competition  
**Date:** Oct 2026 – Present  
**Tools:** Python, PyTorch, RDKit, Google Colab (T4 GPU)  
**Code:** Private until the competition closes on December 14, 2026, then public

[← Back to Projects](/projects/)

---

## The problem

A mass spectrometer breaks a molecule into fragments and measures their masses. An LC-MS/MS spectrum is basically a list of fragment masses and intensities. Working backwards from that list to the molecule that produced it is one of the big bottlenecks in finding new natural products and drug candidates, because most molecules in a sample have never been seen before.

The CASMI 2026 competition asks for exactly that. Each test molecule gets a ranked list of up to 25 guesses, and only an exact structure match counts (MRR@25). The hardest test molecules aren't in any database at all, so they have to be generated **de novo**, from the spectrum alone.

---

## Why BDH

Most spectrum-to-structure models, like MS2Mol, are transformers. The Dragon Hatchling (BDH) is a newer post-transformer architecture with sparse, positive activations and Hebbian-style gating. That makes it closer to how biological neurons work, and potentially easier to interpret.

BDH was built for language modeling. I wanted to see whether it could handle a hard generative science task, not just text. Taking a known benchmark and swapping in a new architecture also gave me a clear point of comparison.

## Hypothesis

If BDH really works as a general-purpose sequence model, it should be able to learn the spectrum-to-SMILES mapping at least as well as a transformer of the same size, trained on the same data the same way.

That last part matters. The only fair test is a **same-size transformer control** run through my exact pipeline, with the same data order and schedule. I ran that control in December (results below).

---

## Setup

**Data.** The CASMI 2026 training set: about 2.4M spectra from about 275k molecules, so roughly 9 spectra per molecule.

**Leak-free splits.** If you split by spectrum, the same molecule lands in both train and validation and the model just memorizes it. I split by molecule from the start. Later I added a harder **novel-chemistry split**: 500 held-out molecules whose closest training molecule has Tanimoto similarity below 0.4. That's my stand-in for the competition's "not in any database" molecules.

**Model.** The spectrum goes in as a prefix (adduct, precursor mass, then up to 256 peaks), and the model writes the molecule as a SMILES string one token at a time.
- **Fourier-feature m/z encoding:** fragment masses are continuous numbers, so each mass is encoded as sines and cosines at 128 wavelengths. This lets the model tell apart fragments with the same nominal mass, like CO (27.995) vs N₂ (28.006).
- **Atom-level SMILES tokenizer:** atoms, bonds and ring closures as tokens.
- From V2.6 on, a **BDH encoder–decoder**: one BDH stack reads the spectrum, a second writes the molecule. BDH has no cross-attention, so the encoder's output is fed to the decoder as its prefix.

**Evaluation.** Exact match (InChIKey first block, the competition's match rule) and MRR, plus Tanimoto similarity and validity as diagnostics. Most evals use the same 200 held-out molecules with beam search width 10, so single exact hits are noisy. I report counts, not just percentages.

---

## Progress log

### v1 and v2: getting it to write chemistry (Oct 14–15)

v1 was a proof of concept in Colab. v2 added the atom-level tokenizer and Fourier m/z encoding. Early on, the model mostly wrote carbon chains. Then it started attempting rings and branches and failing to close them, so validity actually dropped (36% → 8%) before it climbed back to 20%.

At step 10,114, validity was stuck around 20% and top-1 Tanimoto was 0.014. **I called it a ceiling and planned a redesign. That call was wrong.**

### Debugging instead of redesigning (Oct 21)

Before changing the architecture, I made sure the pipeline actually worked:
- **Overfit test:** train on 100 molecules until it memorizes them. It hit 100% exact recall.
- **Spectrum swap:** give the model another molecule's spectrum, or just another molecule's fragment peaks. It wrote the partner's molecule 100% of the time, so it really was reading the peaks.

The machinery was fine. The real problem showed up in the training code. v2 had only seen about 16% of one pass over its data, and its learning rate schedule was sized for 60k steps, so at 10k it was still at about 95% of peak and had never annealed.

The model was also too slow. With 8,192 neurons per head, a T4 could only push about 16 spectra per second. Dropping to 2,048 neurons per head gave about 4× the throughput, so a smaller model could see far more data in the same Colab time.

### V2.1: the smaller model wins (Oct 21–23)

Same data, smaller model, a schedule that actually anneals, and 50% precursor masking:
- **Validity:** 11.5% → 96.5%
- **Top-1 Tanimoto:** 0.014 → 0.207, about 15×
- **First exact hits:** at beam 25 on 500 molecules, the exact structure was in the top 25 for 3.6% (18/500), but at rank 1 for only 2.

Two diagnostics shaped everything after this:
- **Conditioning ablation.** Giving the model the right spectrum cut its per-token loss roughly in half compared to no spectrum, and most of that came from the fragment peaks, not the precursor mass. It does use the spectrum, but only partly.
- **Plateau.** Training loss kept falling while validation flattened. The model wasn't out of capacity. It had run out of new chemistry: about 9 spectra per molecule meant it started memorizing molecules.

And one correction to my own reading. I first thought ranking was the bottleneck, since the right answer was often in the beam but not first. Then I counted: for 96% of molecules the right structure wasn't in the top 25 at all. **Generation is the main problem, not ranking.**

### Professor's idea: anti-Hebbian learning (V2.3–V2.5, Oct 28 – Nov 5)

My professor suggested adding anti-Hebbian learning, where neurons that fire together get pushed apart instead of linked. I expected a negative result but tested it properly, in two forms:
- **V2.3, lateral inhibition:** neurons co-active with earlier tokens get suppressed. The learned strength grew, but the effect on activity stayed around 1%. Validation matched the baseline within noise.
- **V2.5, signed scores:** a learned per-neuron baseline so mismatched neurons count against each other. The baseline never moved from its starting value.

Both were negative. Working through it also showed that one of my assumptions was wrong: BDH's attention scores can already be negative, because RoPE rotates them, so "context can't push away" was never true in the first place.

### Adduct input and a bigger model (V2.2, V2.4, V2.5)

- **Adduct token:** the model clearly reads it (shuffling adducts raises validation loss), but the gain was within noise. Kept by default, since about 25% of spectra are negative mode and about 14% are dimers.
- **Back to 8,192 neurons per head:** at the batch size a T4 can fit, it saw half as many spectra as V2.1 and finished behind it. **Data seen, not model size, was the binding limit.**

### Encoder–decoder and an honest novel-chemistry test (V2.6–V2.8, Nov 19–22)

- **V2.6:** separate BDH encoder and decoder (about 12.8M parameters), 256 peaks. Slightly better validation loss than V2.1 and still improving at the end, plus about 8× faster evals, since the encoder runs once per spectrum.
- **Fixing the novel split:** my first "novel" split held out whole scaffolds, but only 5 of 500 molecules turned out to be truly far from the training set, because close analogs stayed in. I rebuilt it by distance, so every held-out molecule's nearest training neighbor is below 0.4 Tanimoto.
- **V2.7 vs V2.8, frequency weighting:** weighting each molecule equally (as MS2Mol does) slowed training a lot. Rerunning with weighting off and everything else identical (V2.8) confirmed weighting was the cause.
- **V2.8**, trained on 3.84M spectra: exact structure in the top 10 for **12 of 200** held-out molecules, top-1 Tanimoto 0.258. On the novel split, 1 of 500. Novel chemistry is still far harder.

### The transformer control (Dec 6)

This is the test my hypothesis depends on. A transformer encoder–decoder with matched parameters (about 12.8M), the same pipeline, seed, data order and schedule, compared step for step with V2.8 up to step 30,000:

| At step 30,000 | BDH (V2.8) | Transformer |
|---|---|---|
| Validation loss | 0.389 | 0.386 |
| Novel-chemistry validation loss | 0.721 | 0.650 |
| Top-1 Tanimoto (200 molecules) | 0.210 | 0.251 |
| Exact in top 10 (of 200) | 6 | 2 |
| Training speed on a T4 | 1× | about 8× |

On familiar chemistry, BDH reached **parity** with the transformer, which is what the BDH paper claims. On novel chemistry, the transformer was **better at every check**. BDH fits the training set more tightly at the same validation loss, which means it memorizes more and generalizes less. The exact-hit difference (6 vs 2) is within noise at 200 molecules.

So far, the answer to my question is: **BDH can do this task, but it shows no advantage over a standard transformer, and it costs about 8× more to train.** That's one seed, one size and one BDH configuration, so not the final word.

### V3.0: attacking memorization (Dec 6)

Warm-started from V2.8, with three changes aimed at the memorization problem:
- **Randomized SMILES:** the same molecule written in different valid ways, so it can't memorize one string.
- **Natural-product pretraining for the decoder:** extra batches of molecules from the open COCONUT database, so it learns more chemistry than the competition data alone contains. Validation and novel-split molecules were filtered out.
- **Fingerprint head:** the encoder also predicts the molecule's fingerprint.

Novel-chemistry loss dropped by 0.15, the biggest change of any run. On the 200 held-out molecules, it gave the best results so far: top-1 Tanimoto **0.293**, and the exact structure in the top 10 for **11 of 200**, with **2 at rank 1**.

---

## Results so far

Same 200 held-out molecules, beam width 10:

| Run | Valid candidates | Top-1 Tanimoto | Best-of-10 Tanimoto | Exact in top 10 |
|---|---|---|---|---|
| v2 (step 10,114) | 11.5% | 0.014 | 0.051 | 0 / 200 |
| V2.1 (final) | 96.5% | 0.207 | 0.319 | 3 / 200 |
| V2.6 (final) | 97.9% | 0.209 | 0.309 | 5 / 200 |
| V2.8 (final) | 97.2% | 0.258 | 0.391 | 12 / 200 |
| V3.0 (final) | 97.4% | 0.293 | 0.405 | 11 / 200 |

These are validation results on held-out molecules, not leaderboard scores. Tanimoto is on Morgan fingerprints (radius 2).

---

## What I learned

- **Check the pipeline before blaming the idea.** My first "ceiling" was a data and learning rate problem. An overfit test and a spectrum swap would have saved me from redesigning a model that worked.
- **On a T4, data beats size.** A 4× smaller model that sees 4× more spectra wins.
- **The split matters as much as the model.** A scaffold holdout looked novel and wasn't. Measure distance to the training set instead of assuming it.
- **Run the control.** Without the same-size transformer, I'd have reported BDH's numbers with nothing to compare them to.
- **Negative results count.** Two anti-Hebbian variants didn't work, and running them properly is how I found my wrong assumption about BDH's attention.

---

## What's next

- **Look inside the model.** BDH's main promise is interpretability. The plan is to build each head's neuron-to-neuron graph, look for communities of neurons, check them against random baselines, and then see whether they line up with chemical features.
- **Finish the competition.** It closes December 14, 2026.
- **Release the code and a full write-up** after it closes.

---

## Key references

1. Kosowski et al. (2025). *The Dragon Hatchling: The Missing Link between the Transformer and Models of the Brain.* arXiv:2509.26507 (preprint).
2. Butler et al. (2023). *MS2Mol: A transformer model for illuminating dark chemical space from mass spectra.* ChemRxiv (preprint).
3. Bushuiev et al. (2024). *MassSpecGym: A benchmark for the discovery and identification of molecules.* NeurIPS 2024 Datasets & Benchmarks.
4. Neo et al. (2025). *One Small Step with Fingerprints, One Giant Leap for De Novo Molecule Generation from Mass Spectra.* arXiv:2508.04180 (preprint).
5. Enveda (2026). [CASMI 2026 competition on Kaggle](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra).
