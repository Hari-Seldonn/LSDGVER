<div align="center">

# MAARE

### CLIP-Based Multimodal Affective Understanding and Cross-Domain Recognition

**Multi-Aspect Affective Representation Enhancement for Low-Shot Single-Source Domain Generalization in Visual Emotion Recognition**

**AAAI 2027**

Tingxun Liu, Wei Song<sup>*</sup>, Yanling Du

College of Information Technology, Shanghai Ocean University

<sup>*</sup>Corresponding author

[![Paper](https://img.shields.io/badge/AAAI_2027-Paper-4B6CB7)](MAARE_AAAI2027.pdf)
[![arXiv](https://img.shields.io/badge/arXiv-2612.14688-B31B1B)](https://arxiv.org/abs/2612.14688)
[![Backbone](https://img.shields.io/badge/Backbone-CLIP_ViT--B%2F32-527A60)](#method)
[![Setting](https://img.shields.io/badge/Setting-1--Shot_%26_5--Shot-8C6BB1)](#task-and-benchmarks)

[Paper](MAARE_AAAI2027.pdf) | [Extended Version](https://arxiv.org/abs/2612.14688) | [Method](#method) | [Results](#main-results) | [Citation](#citation)

**Learn from a few labeled images in one domain. Recognize emotions across unseen visual styles.**

</div>

## Overview

Emotion can be conveyed by an action, a facial expression, an object, a scene, or simply the brightness and color of an image. These cues vary across photographs, stickers, and paintings, making cross-domain emotion recognition difficult when labeled data are scarce.

We introduce **MAARE**, a CLIP-based framework for **multimodal affective understanding and cross-domain visual emotion recognition**. MAARE connects textual semantic knowledge with visual evidence from six affective aspects, then adaptively integrates these cues with CLIP's global image representation. The resulting vision-language representation supports emotion recognition from only **1 or 5 labeled source-domain images per class**, with target domains reserved for evaluation.

<p align="center">
  <img src="assets/maare/motivation.png" alt="Variability and interaction of affective cues across images, and the motivation for MAARE" width="760">
</p>

*Different images convey the same emotion through different combinations of affective cues. MAARE learns to extract and combine this evidence across domains. Adapted from Figure 1 of the paper.*

### Highlights

- **A low-shot generalization setting.** We study low-shot single-source domain generalization for visual emotion recognition (LSSDG-VER), learning from one labeled source domain and evaluating on stylistically distinct unseen domains.
- **Language-guided visual evidence.** CLIP-derived semantic anchors guide the extraction of cues related to human actions, objects, scenes, facial expressions, brightness, and color.
- **Input-dependent affective fusion.** A mixture of aspect experts and a Transformer-based Affective Resonator integrate local affective semantics with global visual context.
- **Strong average recognition accuracy.** MAARE achieves **48.99% in 5-shot** and **42.97% in 1-shot** evaluation across six target domains, with particularly strong performance on SER30K and Abstract.

## Method

<p align="center">
  <img src="assets/maare/framework.png" alt="MAARE framework with AMDRE, ESS, ATPL, and the vision-language affective classifier" width="1100">
</p>

*MAARE combines the Affective Multi-Aspect Discriminative Representation Encoder (AMDRE), Emotion Semantic Synthesizer (ESS), and an auxiliary Affective Text Prompt Learner (ATPL). Both CLIP encoders remain frozen. Target-domain images enter the model only for inference. Figure 2 of the paper.*

### 1. Affective Multi-Aspect Discriminative Representation Encoder

**AMDRE** extracts structured affective evidence from CLIP patch features. Each aspect uses four semantic queries initialized from frozen CLIP text embeddings, together with a free learnable query. Learnable residuals allow the semantic queries to adapt under regularization.

The six query groups share a patch-wise cross-attention module. Their responses are aggregated and combined with the corresponding aspect anchors to produce six aspect representations:

| Affective aspect | Evidence considered |
| :--- | :--- |
| Human actions | Activities and interactions that convey emotion |
| Objects | Emotion-relevant entities and their semantic roles |
| Scenes | Environmental context and scene atmosphere |
| Facial expressions | Visible facial affective cues |
| Brightness | Illumination and light-dark characteristics |
| Color | Color-related affective information |

### 2. Emotion Semantic Synthesizer

**ESS** assigns an independent expert to each aspect. A router uses the global image feature and the mean aspect representation to estimate image-dependent expert weights. The six weighted expert tokens and the global CLIP token are processed by the **Affective Resonator**, a Transformer encoder that models global-aspect dependencies. Its interaction increment is projected and injected into the original global feature through a learnable non-negative scale.

**All six experts participate in the prediction path.** Top-k selection, with a default of two experts, is used during training for auxiliary supervision and load statistics. Final recognition uses dense expert weighting.

### 3. Affective Text Prompt Learner

During training, **ATPL** uses class-specific attribute descriptions generated by GPT-5 to construct an auxiliary, image-conditioned text representation. This branch complements classification against generic category text features. At inference, the model retains the generic category text branch and predicts emotions by matching it to the enhanced visual feature.

### Optimization

The training objective combines recognition and prompting constraints, aspect representation constraints, and routing regularization:

$$
\mathcal{L}_{\mathrm{total}} =
\mathcal{L}_{\mathrm{base}} +
\mathcal{L}_{\mathrm{aspect}} +
\mathcal{L}_{\mathrm{moe}}.
$$

The aspect objective encourages emotion discrimination, complementary aspect representations, and stable semantic queries. The routing objective combines supervised contrastive learning on the auxiliary sparse expert representation with load balancing. Under strict **1-shot** supervision, the aspect-level and fusion-level supervised contrastive losses are disabled because distinct same-class positive pairs are unavailable.

## Task and Benchmarks

**LSSDG-VER** uses a shared six-class label space across source and target domains: **surprise, happiness, disgust, fear, sadness, and anger**. Training uses 1 or 5 labeled images per class from a single source domain; target-domain data are unavailable during training.

In the main experiments, **EmoSet (E)** is the source domain. The trained model is evaluated directly on six target datasets:

| Role | Dataset | Symbol | Visual domain |
| :--- | :--- | :---: | :--- |
| Source | EmoSet | E | Real-world scenes |
| Target | EmotionROI | R | Real-world images |
| Target | SER30K | S | Stickers |
| Target | Abstract | P | Abstract paintings |
| Target | ArtPhoto | A | Art photography |
| Target | Emo8 | U | Mixed images |
| Target | FI | F | Real-world images |

All results report classification accuracy (%) averaged over five runs. **Avg** in the main comparison is the unweighted mean across **R, S, P, A, U, and F**. All available FI images are used for target evaluation because FI does not provide a publicly available fixed test partition.

## Main Results

### Source-domain 5-shot

| Method | R | S | P | A | U | F | Avg |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CLIP (zero-shot) | 42.40 | 47.30 | 18.20 | 35.70 | 41.60 | 46.00 | 38.53 |
| PromptSRC | 54.90 | 52.90 | 26.22 | 39.42 | 46.84 | 45.46 | 44.29 |
| SPG | 38.42 | 37.46 | 19.08 | 29.20 | 33.60 | 30.26 | 31.34 |
| MMA | 49.80 | 56.54 | 22.07 | 37.07 | 38.07 | 35.62 | 39.86 |
| LwEIB | 41.48 | 54.16 | 21.00 | **41.84** | 42.31 | 39.07 | 39.98 |
| SkipT | 54.70 | 46.00 | 25.22 | 39.66 | 45.44 | 47.32 | 43.06 |
| MMRL++ | **55.04** | 47.34 | 29.84 | 38.58 | 47.60 | 46.70 | 44.18 |
| **MAARE (ours)** | 54.31 | **60.11** | **42.21** | 39.83 | **49.00** | **48.48** | **48.99** |

### Source-domain 1-shot

| Method | R | S | P | A | U | F | Avg |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CLIP (zero-shot) | 42.40 | 47.30 | 18.20 | 35.70 | 41.60 | **46.00** | 38.53 |
| PromptSRC | **47.92** | 43.84 | 22.58 | 38.72 | **43.52** | 38.48 | 39.18 |
| SPG | 39.12 | 37.16 | 24.64 | 28.50 | 34.80 | 32.06 | 32.71 |
| MMA | 41.68 | 54.12 | 13.36 | 33.20 | 34.78 | 28.73 | 34.31 |
| LwEIB | 41.38 | 53.68 | 21.29 | **41.81** | 42.36 | 38.81 | 39.89 |
| SkipT | 44.42 | 45.04 | 17.06 | 36.86 | 41.48 | 45.58 | 38.41 |
| MMRL++ | 46.98 | 40.84 | 26.36 | 36.44 | 42.60 | 43.62 | 39.47 |
| **MAARE (ours)** | 45.45 | **54.27** | **38.21** | 34.94 | 41.42 | 43.52 | **42.97** |

*Results are reproduced from Table 1 of the paper. Bold indicates the highest value among the methods listed in each table. CLIP is evaluated without task-specific training. The paper also includes full-source KCDP results as a reference; those results use a different supervision budget and are not included in these low-shot comparison tables.*

MAARE improves average accuracy over the strongest competing low-shot method by **4.70 percentage points in 5-shot** and **3.08 points in 1-shot**. On Abstract, its accuracy reaches **42.21%** and **38.21%**, respectively, compared with **18.20%** for zero-shot CLIP. The gains vary across domains; MAARE achieves the best overall average while some competing methods remain stronger on individual targets.

### Generalization from different source domains

<p align="center">
  <img src="assets/maare/source_robustness.png" alt="Radar plots comparing transfer from six source domains to Abstract under 5-shot and 1-shot supervision" width="860">
</p>

*With Abstract (P) fixed as the unseen target, MAARE is evaluated using E, S, R, F, U, and A as separate source domains. It obtains the highest accuracy among the compared methods on all six transfer pairs in both settings. Left: 5-shot. Right: 1-shot. Figure 3 of the paper.*

## Ablation Studies

### Complementary contributions of AMDRE and ESS

| Configuration | R | S | P | A | U | Avg |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | 52.46 | 55.32 | 35.79 | 39.01 | 47.91 | 46.10 |
| Baseline + ESS | 51.55 | 57.57 | 37.29 | 37.44 | 47.82 | 46.33 |
| Baseline + AMDRE | **54.92** | 56.89 | 36.36 | 38.86 | **49.31** | 47.27 |
| **Baseline + AMDRE + ESS** | 54.31 | **60.11** | **42.21** | **39.83** | 49.00 | **49.09** |

*Table 2 of the paper. The baseline is a closed-set adaptation of OSLoPrompt. These 5-shot ablations average over **five** targets, R, S, P, A, and U; FI is excluded. Their **49.09%** average therefore differs from the **48.99%** six-target average in the main comparison.*

The complete model improves the five-target average by **2.99 percentage points** over the baseline. AMDRE and ESS contribute complementary improvements, with their combination providing the strongest overall result.

<details>
<summary><strong>Additional design ablations</strong></summary>

All values below are five-target mean accuracies under 5-shot supervision, reproduced from Table 3.

| Design choice | Variant | Avg (%) |
| :--- | :--- | ---: |
| Query initialization | Random | 46.43 |
| Query initialization | Semantic anchors | **49.09** |
| Aspect combination | 2 aspects: colorfulness and scene | 47.34 |
| Aspect combination | 2 aspects: object and brightness | 47.16 |
| Aspect combination | 4 aspects | 47.30 |
| Aspect combination | All 6 aspects | **49.09** |
| Fusion strategy | No fusion layer | 47.72 |
| Fusion strategy | Gated residual MoE | 48.06 |
| Fusion strategy | Global-query cross-attention | 46.45 |
| Fusion strategy | MAARE fusion | **49.09** |
| Expert representations retained for fusion | 2 | 46.67 |
| Expert representations retained for fusion | 4 | 47.03 |
| Expert representations retained for fusion | 6 | **49.09** |

</details>

### Adaptive routing and training objectives

<p align="center">
  <img src="assets/maare/routing_weights.png" alt="Accuracy comparison of adaptive, equal, random, and unweighted expert fusion on Abstract and FI" width="820">
</p>

*Adaptive expert weighting achieves 42.21% on E to P and 48.48% on E to F, exceeding the equal, random, and unweighted variants evaluated in the paper. Figure 4.*

<p align="center">
  <img src="assets/maare/loss_ablation.png" alt="Effect of aspect and routing losses on EmotionROI and Abstract accuracy" width="820">
</p>

*Combining aspect representation constraints with routing regularization yields the strongest result on both evaluated targets. Figure 5.*

## Representation Analysis

<p align="center">
  <img src="assets/maare/feature_visualization.png" alt="Cross-domain t-SNE visualization before and after MAARE enhancement for EmoSet and SER30K" width="820">
</p>

*Cross-domain t-SNE visualization for EmoSet to SER30K. Left: original CLIP features. Right: MAARE's multi-aspect fused features. Blue and red indicate source and target samples. The enhanced features show greater source-target overlap in this two-dimensional projection. Figure 6 of the paper.*

The paper also measures source-target discrepancies in CLIP feature space. These measurements help contextualize the strong results on SER30K and Abstract, which exhibit larger discrepancies than EmotionROI and ArtPhoto in the evaluated comparisons.

| Transfer pair | MMD squared | CLIP-FID | Proxy A-distance |
| :--- | ---: | ---: | ---: |
| E to R | 0.1068 | 15.7095 | 1.4380 |
| E to A | 0.2164 | 27.3508 | 1.8264 |
| E to S | 0.6665 | 58.8522 | 1.9916 |
| E to P | 0.7962 | 68.0726 | 1.9762 |

*Table 4 of the paper. Smaller values indicate smaller feature-distribution discrepancies.*

## Reproducibility

The following settings summarize the experimental configuration reported in the paper.

| Item | Configuration |
| :--- | :--- |
| Backbone | Pretrained CLIP ViT-B/32 |
| CLIP image and text encoders | Frozen |
| Trainable components | Prompt parameters, AMDRE, ESS, and auxiliary heads |
| Source supervision | 1 or 5 labeled images per class |
| Optimizer | AdamW |
| Epochs | 20 |
| Batch size | 8 |
| Random seeds | 42, 43, 44, 45, 46 |
| Prompt context length | 4 |
| Prompt learning rate | 0.0015 |
| Projection and cross-attention learning rate | 0.001 |
| Weight decay | 0.0001 |
| Affective aspects | 6 |
| Queries per aspect | 4 semantic queries + 1 free query |
| Auxiliary Top-k | 2; all 6 experts retained for prediction |
| Hardware used in the paper | NVIDIA TITAN RTX, 24 GB |

**Evaluation protocol.** Harmonize each dataset to the six emotion categories, sample the source-domain training images for each seed, and train using source-domain data alone. Apply the trained model directly to each target domain and report the mean accuracy over five runs. Keep the six-target main average and the five-target ablation average separate.

**Inference.** Encode the image, extract the six aspect representations, apply dense input-dependent expert weighting, and fuse the expert tokens with the global CLIP token. Compare the enhanced image feature with generic emotion-category text features using cosine similarity. The auxiliary ATPL branch is removed for inference.

## Citation

If you find this work useful, please cite our paper:

```bibtex
@inproceedings{liu2027maare,
  title     = {Multi-Aspect Affective Representation Enhancement for Low-Shot Single-Source Domain Generalization in Visual Emotion Recognition},
  author    = {Liu, Tingxun and Song, Wei and Du, Yanling},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

For the extended version:

```bibtex
@article{liu2026maare,
  title   = {Multi-Aspect Affective Representation Enhancement for Low-Shot Single-Source Domain Generalization in Visual Emotion Recognition},
  author  = {Liu, Tingxun and Song, Wei and Du, Yanling},
  journal = {arXiv preprint arXiv:2612.14688},
  year    = {2026}
}
```

## Contact

- **Tingxun Liu:** [m250752229@st.shou.edu.cn](mailto:m250752229@st.shou.edu.cn)
- **Wei Song (corresponding author):** [wsong@shou.edu.cn](mailto:wsong@shou.edu.cn)
- **Yanling Du:** [yldu@shou.edu.cn](mailto:yldu@shou.edu.cn)
