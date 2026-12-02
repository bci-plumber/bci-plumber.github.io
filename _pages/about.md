---
permalink: /
title: ""
excerpt: ""
description: "Xinyu (Catherine) Tian — senior undergraduate at Tsinghua University, Zhili College, and visiting student at UC San Diego. Benchmarking and mechanistic interpretability of vision-language models."
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

<div class="hero">
  <div class="hero__side">
    <h1 class="hero__name">Xinyu (Catherine) Tian</h1>
    <img class="hero__portrait" src="images/profile.jpg" alt="Xinyu (Catherine) Tian">
    <p class="hero__meta"><a href="mailto:tianxy23@mails.tsinghua.edu.cn">tianxy23@mails.tsinghua.edu.cn</a> &middot; <a href="files/Xinyu_Tian_CV.pdf">CV (PDF)</a> &middot; <a href="files/Xinyu_Tian_SOP.pdf">Statement of Purpose (PDF)</a></p>
  </div>
  <div class="hero__bio">
    <p>I am a senior undergraduate from <a href="https://www.tsinghua.edu.cn/en/">Tsinghua University</a>, <a href="https://www.zlc.tsinghua.edu.cn/EN/en.htm">Zhili College</a>, and currently a visiting student at <a href="https://ucsd.edu/">UCSD</a>. Prior to this, I worked as a research intern under Xiaorong Gao and Bo Hong on non-invasive and invasive <strong>brain-computer interfaces</strong>, and spent a happy spring in 2026 at <a href="https://www.kch.nhs.uk/">King's College Hospital</a> supervised by Antonio Valent&iacute;n working on neuromodulation in epilepsy.</p>
    <p>Earlier, I studied the human brain, an intrinsically <strong>black-box intelligence that does not explain itself</strong>. Now, I benchmark and mechanistically interpret vision-language models, intelligence systems that <strong>can be opened up and intervened on</strong>. My work moves from decoding neural signals into intentions to decoding hidden layers into concepts, and from steering neural activity with neuromodulation to steering model behavior with activation vectors.</p>
  </div>
</div>

# 📝 Publications

**[GazeAgent: VLM-Guided Implicit Gaze Calibration from Egocentric Multimodal Behavior for AI Glasses](https://arxiv.org/abs/2610.24364)**  
Yuhong Zhang, Khanh An Nguyen, **Xinyu Tian**, KungYi Chang, Abraham Padua, Yuchen Xu, Ying Choon Wu, Gert Cauwenberghs, Tzyy-Ping Jung  
Preprint &middot; [arXiv:2610.24364](https://arxiv.org/abs/2610.24364)

# 🔬 Research Projects

## Egocentric Gaze and Vision–Language Models

**Causal Alignment of Human Gaze and Vision–Language Model Attention** · UC San Diego · 2026.07 – present · *group leader*
- Used human fixations as a causal probe in [LLaVA](https://llava-vl.github.io/) and [Qwen2-VL](https://github.com/QwenLM/Qwen2-VL), separating *sufficiency* from *necessity* against ground-truth gaze from the [VQA-MHUG](https://aclanthology.org/2021.conll-1.3/) corpus
- **Sufficiency**: patching activations at gaze-peak image tokens recovered task accuracy, and ablating them hurt accuracy more than matched random ablation (preliminary; *p* < 0.01, N = 120; being re-run at higher power)
- **Necessity**: a grid search across visual tokens found the highest-impact activations *do not* sit at the gaze peak — human fixation marks a real causal site, but the primary decision signal lies elsewhere, a mismatch that benchmark accuracy hides
- Implemented in [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens), following the [ARENA 3.0](https://www.arena.education/) mechanistic-interpretability methodology

**Deriving Pseudo-Calibration Targets from Precise Visual Attention** · UC San Diego, Jung Lab · 2026.04 – 2026.09 · *part of GazeAgent (third author)*
- Benchmarked nine VLMs on validating precise-visual-attention events and localizing their targets from egocentric video, gaze and IMU streams
- Fine-tuned Qwen3.5-35B-A3B with LoRA on human-consensus labels, raising validation accuracy from 75.0% to 89.5% (Claude Opus 4.6: 81.4%)
- Designed the recall-oriented multimodal detector and the annotation criteria; five annotators converged to a median 1.93° on targets of median width 13°

**Is Egocentric Gaze Autoregressive? Toward a Gaze Foundation Model** · Independent project (remote) · 2026.04 – 2026.06
- Built a gaze-tokenization pipeline on Microsoft HoloAssist: projected HoloLens gaze into RGB frames via depth (758k samples, 143 sessions), with five gaze representations and eight tokenizers feeding transformer sequence models
- Found next-fixation prediction dominated by temporal continuity: the best model beat a persistence baseline by only 3.2%, and instruction text added no gain, suggesting gaze needs external task context rather than autoregression
- This finding informed the context-driven design of GazeAgent above

## Brain–Computer Interfaces for Real-Time Control

**Low-Fatigue Stimulus Design for SSVEP Spellers** · Tsinghua University, Gao Lab · 2025.02 – 2026.01 · *group leader*
- Replaced high-depth brightness flicker with low-depth and text-based stimuli, targeting the flicker sensation that limits how long a speller can be used rather than its peak accuracy
- Encoded three levels of Chinese linguistic structure — *zi* (character), *ci* (word) and *chengyu* (phrase) — to improve decoding robustness across units of different length
- Benchmarked FBCCA, TDCA and TRCA on accuracy and runtime across EEG from ten subjects; the low-depth study was conducted independently

**Real-Time Wheelchair Navigation via a Text-Based SSVEP Interface** · Tsinghua University, Gao Lab · 2025.06 – 2025.09 · *group member*
- Built a closed-loop interface issuing seven directional commands — forward, back, left, right, two rotations and stop — at 0.5 s decision intervals using calibrated TDCA
- Presented text-coded stimuli through an AR headset, trading peak decoding accuracy for stimuli a user can tolerate across a full session
- Validated and debugged the deployed system for the World Robot Contest

## Computer Vision and Signal Processing for Clinical Assessment

**Automatic Detection of SPES Artifacts in ECoG** · King's College London · 2026.01 – 2026.03 · *group leader*
- Built an [EEGLAB](https://eeglab.org/) plugin that flags single-pulse electrical stimulation artifacts for seizure-onset-zone identification, replacing exhaustive visual inspection with a human-in-the-loop review step
- Across the five clinical recordings available, tuned detection caught every artifact with under 5% false positives and cut review time by roughly 80% (approximate figures on a small sample)
- Deliberately rule-based rather than learned, so a clinician can predict and audit its behaviour

**Stereo Vision-Based ARAT Automation as Paralysis Rehabilitation Benchmark** · Tsinghua University, Hong Lab · 2025.08 – 2025.12 · *group leader*  
*Part of EBR, a minimally invasive BCI rehabilitation system funded as a key project by the Tsinghua Innovative Research Commission*
- Designed the system architecture for scoring the Action Research Arm Test from stereo camera video, combining binocular stereo vision with CAD-based 6D pose estimation; implementation is ongoing
- Proposed tensor decomposition for dimensionality reduction in motor-imagery decoding
- Supported ECoG data collection from patients

# 📖 Educations

- *2023.09 – 2027.06 (expected)*, B.S. in Biology, [Zhili College](https://www.zlc.tsinghua.edu.cn/EN/en.htm), [Tsinghua University](https://www.tsinghua.edu.cn/en/), Beijing — GPA 3.9/4.0 · rank 3/35 · Advisors: Prof. Xiaorong Gao and Prof. Bo Hong
- *2026.06 – 2026.12*, Visiting Student, Swartz Center for Computational Neuroscience, [University of California San Diego](https://ucsd.edu/) — Advisor: Prof. Tzyy-Ping Jung
- *2026.01 – 2026.03*, Visiting Student, Institute of Psychiatry, Psychology & Neuroscience, [King's College London](https://www.kcl.ac.uk/ioppn) — Advisor: Dr. Antonio Valent&iacute;n


# 💬 Talks and Seminars

- *2026.06.03*, \[Journal Club\] [**Active Use of Latent Tree-Structured Sentence Representation in Humans and Large Language Models**](https://www.nature.com/articles/s41562-025-02297-0), Gao Lab Meeting
- *2025.11.22*, \[Journal Club\] [**NetFormer: An Interpretable Model for Recovering Dynamical Connectivity in Neuronal Population Dynamics**](https://openreview.net/forum?id=bcTjW5kS4W), Hong Lab Meeting
- *2025.10.18*, \[Symposium\] **Dream Engineering: From Targeted Memory Reactivation to Visual Reconstruction**, Tsinghua Academy Elite Scholars Program
- *2025.08.23*, \[Journal Club\] **From Psychoacoustic Category Boundaries to Cortical Feature-Tuned Ensembles: Edward Chang's Research on Speech Perception**, Hong Lab Meeting
- *2025.03.21*, \[Symposium\] **Boolean Network Models: Toward Interpretable and Robust Biomodeling** (with Zezhao Wu), Tsinghua Academy Elite Scholars Program

<p class="site-credit">Built with the <a href="https://github.com/RayeRen/acad-homepage.github.io">AcadHomepage</a> template by Yi Ren (RayeRen), used under the MIT License.</p>
