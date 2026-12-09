---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **M.S. in Data Science**, University of Houston–Clear Lake, expected May 2027
  * Coursework: Database Systems, Data Science, Applied Statistical Methods
* **B.S. in Bioinformatics**, St. Edward's University, December 2018
  * Coursework: Algorithms, Data Structures, Linear Algebra, Differential Equations, Applied Statistics, Biochemistry, Molecular Biology

Projects
======
Details and links on the [Projects]({{ base_path }}/projects/) page.

* **Spectral Baby Dragon: Molecular Structures from Mass Spectra** (Oct 2026 – Present)
  * Adapted the Dragon Hatchling (BDH) architecture to generate SMILES from LC-MS/MS spectra for the CASMI 2026 Kaggle competition
  * Molecule-level and novel-chemistry splits over ~2.4M spectra; on 200 held-out molecules, valid SMILES rose from 11.5% to ~97% and top-1 Tanimoto from 0.014 to 0.293
  * Same-size transformer control: parity on familiar chemistry, transformer ahead on novel chemistry
  * PyTorch, RDKit. Code goes public when the competition closes on December 14, 2026
* **AudiPaper: Research Paper to Audiobook** (2026)
  * FastAPI app that uses the Claude API to restructure papers into chapters and Coqui XTTS v2 to narrate them with voice cloning
  * Chapter navigation and M4B export with chapter markers via ffmpeg
* **Laila: AI Video Dubbing and Voice Cloning** (Mar 2025 – May 2026)
  * End-to-end pipeline: Demucs → Whisper → MarianMT → XTTS v2 → timed, mixed dub in the original speaker's voice
  * Segment-level time-stretching for sync; multi-speaker mode with pyannote diarization and per-speaker voice cloning
* **Biomedical Paper Summarizer** (2026)
  * Streamlit + Claude API app that extracts objectives, methods, findings, drug targets, and limitations from full papers

Work experience
======
* **Medical Records Retrieval Technician**, Advantmed (2024 – Present)
  * Manage secure retrieval and transmission of Protected Health Information (PHI) across diverse EHR systems with strict data compliance
  * Resolve data access and technical integration issues across clinical environments, maintaining audit trails and secure transmission protocols
  * Recognized as one of the fastest technicians in the company, processing up to 800 records in a single day

* **IT Support Technician**, University of Houston–Clear Lake (2025 – 2026)
  * Troubleshot and resolved IT issues across campus systems, maintaining a 99% user satisfaction rating
  * Supported faculty and staff on Linux/Unix and Windows environments

* **Full-Stack Software Engineer**, Infosys (2022 – 2023)
  * Developed in-house software using Java, Spring Boot, and SQL within a microservices, cloud-based architecture
  * Built REST APIs and backend services; led a 4-person team that brought a password authentication system to production

* **Senior IT Technician**, Dell Technologies (Jun 2019 – Jul 2020)
  * Achieved the highest performance metrics in the department's history, earning recognition from senior management
  * Delivered technical support across federal and commercial clients in high-pressure environments

* **Bioinformatics Researcher**, St. Edward's University (Aug 2017 – Apr 2018)
  * Built ML classifiers (SVM, Random Forest) to distinguish monocot and dicot plant species from metagenomic soil data
  * Processed metagenomic datasets with Python, Pandas, and Bash; used k-fold cross-validation and hyperparameter tuning

Skills
======
* **Languages:** Python, Java, SQL, Bash
* **ML / DL:** PyTorch, scikit-learn, HuggingFace Transformers, RDKit
* **LLMs & Speech:** Claude API, RAG, OpenAI Whisper, Coqui XTTS v2, MarianMT
* **Backend:** FastAPI, Streamlit, Spring Boot, REST APIs
* **Cloud & Tools:** AWS, Linux/Unix, Git, ffmpeg

Certifications
======
* AWS Certified Cloud Practitioner
