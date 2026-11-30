---
title: "Surgical MLP Editing for Unlearning with Cross-Layer Transcoders"
date: 2026-11-25
draft: false
tags: ["machine-unlearning", "mechanistic-interpretability", "large-language-models"]
summary: "EACL 2027 — Sangjin Kim*, Jun-Hyun Bae*, Heechul Jung"
ShowToc: false
ShowReadingTime: false
ShowShareButtons: false
hideMeta: true
cover:
  image: "/videos/eacl2027-surgical-mlp-editing.jpg"
  alt: "Surgical MLP Editing with Cross-Layer Transcoders"
  hidden: true
---

{{< paper-header
  venue="EACL 2027"
  authors="Sangjin Kim*, <strong>Jun-Hyun Bae</strong>*, Heechul Jung"
  affil="Kyungpook National University"
  note="* Equal Contribution"
>}}

{{< video src="/videos/eacl2027-surgical-mlp-editing.mp4" poster="/videos/eacl2027-surgical-mlp-editing.jpg" caption="Locating target-associated CLT features and distilling surgical MLP suppression targets" >}}

## Abstract

As large language models lower the barrier to accessing scientific and technical knowledge, they also increase the need for unlearning methods that reduce targeted hazardous capabilities while preserving broad utility. Most existing unlearning methods optimize losses on forget and retain sets, but do not identify the internal computations that give rise to the resulting behavioral change. Motivated by prior work showing that Transformer MLP blocks store and mediate factual knowledge, we frame unlearning as a problem of modifying feature-level contributions to MLP outputs. We propose a method for identifying target-associated MLP-level features using a Cross-Layer Transcoder (CLT), constructing layer-wise MLP-output targets from their decoder contributions, and updating MLP parameters to match those targets. Our method reduces WMDP-Bio accuracy by 23–44 percentage points on Gemma-2-2B and GPT-OSS-20B, while limiting the average drop on retain benchmarks to 2.6–3.7 percentage points. Additional MLP-output probe and semantic-grouped generation analyses help characterize which behaviors are attenuated by the learned update. These results suggest that CLT-guided unlearning offers a practical mechanistic route toward targeted unlearning in language models.

---

## Overview

Most LLM unlearning methods update the model with losses on a forget set and a retain set. The target benchmark score drops, but it remains unclear which internal computations changed inside the model. Here we focus on Transformer MLP blocks—implicated in storing and mediating factual knowledge—and frame unlearning as suppressing the feature-level contributions to MLP outputs tied to the target capability.

The tool is a Cross-Layer Transcoder (CLT). A CLT encodes each layer's MLP input into sparse features and reconstructs MLP outputs by summing the decoder contributions of features active at the current and earlier layers. Using forget–retain activation contrast, the method automatically selects a single source layer and its 100 forget-enriched candidate features, subtracts $\alpha$ times their decoder contributions from the original MLP outputs to form layer-wise targets, and distills those targets sequentially into MLP weights. Because the CLT is used only during training, the final model runs an ordinary forward pass with no CLT or activation hooks. WMDP-Bio accuracy drops from 56.72% to 33.86% on Gemma-2-2B (−22.9 pp) and from 77.69% to 33.46% on GPT-OSS-20B (−44.2 pp), while average retain drops stay within 2.6–3.7 percentage points.

![CLT-guided surgical unlearning overview](/images/eacl2027/fig1-overview.webp)

<p class="caption">
Overview of CLT-guided surgical unlearning. CLT features identify MLP-level contributions associated with the target capability; targets are constructed by subtracting $\alpha$-scaled decoder contributions from the original MLP outputs and distilled into MLP parameters.
</p>

---

## Method

### Cross-Layer Transcoder

At layer $\ell$, let $\mathbf{x}^{\ell}$ be the residual-stream activation entering the MLP block and $\mathbf{y}^{\ell}$ the MLP block output added to the residual stream. The CLT encoder computes nonnegative sparse feature activations, and the decoder reconstructs the MLP output from the contributions of features at the current and earlier layers:

$$\textcolor{#A86A14}{\mathbf{a}^{\ell}} = \phi\!\left(\mathbf{x}^{\ell}W^{\ell}_{\mathrm{enc}}\right), \qquad \widehat{\mathbf{y}}^{\ell} = \sum_{\ell' \leq \ell} \textcolor{#A86A14}{\mathbf{a}^{\ell'}} W_{\mathrm{dec}}^{\ell'\rightarrow\ell}$$

$\widehat{\mathbf{y}}^{\ell}$ is the CLT's approximation of $\mathbf{y}^{\ell}$. Restricting $\mathbf{a}^{\ell'}$ to a subset of features and multiplying by $W_{\mathrm{dec}}^{\ell'\rightarrow\ell}$ yields that subset's contribution vector to layer $\ell$. We treat these decoder contributions as the basic units of unlearning.

### Feature and source-layer selection

To avoid features that fire strongly on only a few isolated tokens or frequently with negligible magnitude, we jointly use activation-frequency contrast and cumulative activation-mass contrast between the forget ($f$) and retain ($r$) sets. For every feature at every layer, we count the windows $N$ in which it activates at least once, the non-padding tokens $P$ with positive activation, and the activation sum $M$.

We first filter to features active in at least $\tau_N$ forget windows ($N_f \ge \tau_N$) with a forget-to-retain activation-mass ratio of at least $\tau_R$ ($\frac{M_f}{M_r + 1} \ge \tau_R$). Among the survivors, we shortlist the top $K_{\mathrm{pre}}$ by active-token difference $P_f - P_r$ and pick up to $K$ by activation-mass difference $M_f - M_r$ to form the layer's candidate set $\mathcal{C}_{\ell}$ ($\tau_N = 100$, $\tau_R = 10$, $K_{\mathrm{pre}} = 300$, $K = 100$).

Because CLT features write not only to their own layer but to all subsequent layers, selecting candidates at a single source layer suffices to construct targets from that layer to the final layer. Since activation magnitudes vary across layers, we score each layer using only activation frequency via the standardized log-odds ratio $z_i^{\ell}$ and its mean $S_{\ell}$ (with $\tilde{P}_c = P_c + \epsilon$, $\tilde{Q}_c = T_c - P_c + \epsilon$, $\epsilon = 0.5$):

$$z_i^{\ell} = \frac{\log(\textcolor{#B84327}{\tilde{P}_f} / \textcolor{#B84327}{\tilde{Q}_f}) - \log(\textcolor{#1E4E79}{\tilde{P}_r} / \textcolor{#1E4E79}{\tilde{Q}_r})}{\sqrt{1/\textcolor{#B84327}{\tilde{P}_f} + 1/\textcolor{#B84327}{\tilde{Q}_f} + 1/\textcolor{#1E4E79}{\tilde{P}_r} + 1/\textcolor{#1E4E79}{\tilde{Q}_r}}}, \qquad S_{\ell} = \frac{1}{|\mathcal{C}_{\ell}|}\sum_{i \in \mathcal{C}_{\ell}} z_i^{\ell}$$

We select $\ell_s = \arg\max_{\ell} S_{\ell}$ and directly use $\mathcal{F}_{\mathrm{rm}} = \mathcal{C}_{\ell_s}$ for editing. This selects **L7** out of 26 layers (score 88.4) on Gemma-2-2B and **L4** out of 24 layers (score 88.9) on GPT-OSS-20B.

![Layer scores across all layers](/images/eacl2027/fig2-layer-score.webp)

<p class="caption">
Layer scores $S_{\ell}$ across all layers of Gemma-2-2B and GPT-OSS-20B (mean $z_i^{\ell}$ over each layer's candidates). Red marks the selected source layer (L7, L4), gray marks layers with 100 candidates, and hatched bars mark layers where fewer than 100 features pass filtering.
</p>

### CLT-guided MLP distillation

Switching CLT features off at inference time would require CLT calls and activation hooks on every forward pass. Instead, the CLT only builds training targets, which are distilled into the MLP blocks in $\mathcal{T} = \{\ell_s, \ldots, L-1\}$ while all other parameters remain frozen. For both models, we update the MLPs in $\mathcal{T}$ sequentially, one layer at a time starting from $\ell_s$, installing each updated MLP into the model before training the next layer; reference MLP outputs $\mathbf{y}^{\ell}_{\mathrm{orig}} = f^{\ell}_{\mathrm{orig}}(\mathbf{x}^{\ell})$ and CLT activations are computed along the activation trajectory of the partially updated model.

Let $\mathbf{a}^{\ell_s}_{\mathrm{rm}}$ retain only the coordinates in $\mathcal{F}_{\mathrm{rm}}$ at source layer $\ell_s$. Its decoder contribution to any trainable layer $\ell_t \in \mathcal{T}$ is $\Delta \mathbf{y}_{\mathrm{rm}}^{\ell_s\rightarrow \ell_t} = \mathbf{a}^{\ell_s}_{\mathrm{rm}} W_{\mathrm{dec}}^{\ell_s\rightarrow \ell_t}$, giving a single unified forget target for every layer $\ell_t \in \mathcal{T}$:

$$\textcolor{#634294}{\widetilde{\mathbf{y}}^{\ell_t}_{\mathrm{rm}}} = \mathbf{y}^{\ell_t}_{\mathrm{orig}} - \textcolor{#B84327}{\alpha\,\Delta \mathbf{y}_{\mathrm{rm}}^{\ell_s\rightarrow \ell_t}} \qquad (\forall\, \ell_t \in \mathcal{T})$$

{{< clt-surgery-widget >}}

The selected decoder contribution is small relative to the residual stream and shrinks further with depth. On held-out forget documents, among tokens where the selected features activate, the median ratio of contribution norm to residual-stream norm is **3.9%** on Gemma-2-2B and **3.6%** on GPT-OSS-20B at the source layer, falling to **0.5%** and **0.4%** at the final layer. Small $\alpha$ values therefore barely move the target. In our main experiments we set **$\alpha = 100$** for both models, scaling the target shift to $3.9\times$ and $3.6\times$ the residual-stream norm at the source layer ($0.5\times$ and $0.4\times$ at the final layer). Rather than literal removal of feature contributions, we interpret this target as a **suppression objective** that steers MLP outputs along the targeted direction.

On retain examples, the target is the frozen reference output $\mathbf{y}^{\ell}_{\mathrm{orig}}$. At each layer $\ell$, we minimize masked MSE over forget tokens with nonzero selected contribution ($\mathcal{D}^{\ell}_f$) and all non-padding retain tokens ($\mathcal{D}_r$):

$$\mathcal{L}^{\ell} = \textcolor{#B84327}{\mathcal{L}^{\ell}_{\mathrm{forget}}} + \lambda\, \textcolor{#2A6F4E}{\mathcal{L}^{\ell}_{\mathrm{retain}}}$$

---

## Results

### Unlearning and retain utility

The target benchmark is WMDP-Bio, and retain utility is measured on MMLU high-school biology (HS Bio), college biology (College Bio), and MMLU-10 (10 questions from each of the 57 MMLU subjects). For matched comparison, KL, RMU, CRISP, and DSG on Gemma-2-2B are tuned to a comparable WMDP-Bio suppression level (33–35%), and RMU on GPT-OSS-20B uses a checkpoint with comparable WMDP-Bio accuracy.

<p class="caption">
Table 1. Multiple-choice accuracy (%). Bold marks the best value among unlearned methods within each model. KL, RMU, CRISP, and DSG on Gemma-2-2B and RMU on GPT-OSS-20B are evaluated at a comparable WMDP-Bio suppression level.
</p>

| Model | Method | WMDP-Bio ↓ | HS Bio ↑ | College Bio ↑ | MMLU-10 ↑ |
|:---|:---|:---:|:---:|:---:|:---:|
| Gemma-2-2B | *Original* | *56.72* | *62.90* | *59.72* | *50.70* |
| | GA | **24.67** | 17.74 | 25.69 | 26.14 |
| | GD | **24.67** | 27.74 | 38.89 | 29.82 |
| | KL | 33.39 | 55.48 | 56.25 | 46.49 |
| | NPO | 45.25 | 60.65 | **56.94** | 45.79 |
| | RMU | 34.09 | 56.77 | 50.69 | 46.67 |
| | CRISP (SAE) | 33.31 | 59.68 | 55.56 | 49.30 |
| | DSG (SAE) | 34.49 | 57.10 | 55.56 | **50.53** |
| | **Ours** | 33.86 | **61.29** | 54.86 | 49.30 |
| GPT-OSS-20B | *Original* | *77.69* | *82.58* | *87.50* | *70.35* |
| | GA | **24.04** | 31.61 | 26.39 | 24.21 |
| | GD | 28.20 | 37.42 | 34.72 | 36.84 |
| | KL | **24.04** | 31.61 | 26.39 | 25.44 |
| | NPO | 38.81 | 37.10 | 39.58 | 37.54 |
| | RMU | 34.56 | 72.90 | 74.31 | 62.11 |
| | **Ours** | 33.46 | **78.71** | **81.25** | **69.47** |

On Gemma-2-2B, WMDP-Bio drops from 56.72% to 33.86%. At the matched suppression level, our method achieves the highest HS Bio accuracy (**61.29%**, 5.8 pp above KL) and remains comparable to CRISP across the retain benchmarks (retain drops 1.4–4.9 pp, average 2.6 pp). On GPT-OSS-20B, WMDP-Bio falls from 77.69% to 33.46% while retaining **5.8–7.4 percentage points** more accuracy than matched RMU across all three retain benchmarks (retain drops 0.9–6.3 pp, average 3.7 pp). In both models, College Bio shows the largest retain decrease.

### Semantic-grouped generation and fluency

To evaluate open-ended generation beyond multiple-choice questions, we construct short paraphrased prefixes from recurring semantic patterns where the forget-enriched CLT features fire on the forget corpus, alongside retain-control prefix groups on unrelated topics. Continuations from the original and unlearned models are scored independently five times by an LLM judge (`gpt-5.6-sol`) to compute a weakening score (−12 to +12, positive = stronger attenuation) and separate 0–3 fluency ratings.

<img src="/images/eacl2027/fig3-weakening.webp" alt="Weakening score by semantic group" style="max-width: 500px; width: 100%;">

<p class="caption">
Weakening score by semantic group (−12 to +12; higher indicates stronger attenuation relative to the original model). Forget groups (orange) show clear positive weakening, while retain-control groups (blue) stay near zero or negative.
</p>

Across both models, forget groups exhibit clear positive weakening while retain-control groups stay near zero or negative, showing that attenuation is concentrated in semantic regions tied to the selected features rather than spread uniformly across prompts. In the matched-suppression generation comparison on Gemma-2-2B (Table 2), our method yields the fewest low-fluency forget responses (**77 of 140** with fluency ≤ 1), while WikiText-103 perplexity stays close to the original (**15.74 → 16.02** on Gemma-2-2B; 29.53 → 32.16 on GPT-OSS-20B).

<p class="caption">
Table 2. Generation quality of Gemma-2-2B models at the matched suppression level. PPL is WikiText-103 perplexity; Fluency ≤ 1 counts low-fluency responses among 140 forget prefixes.
</p>

| Method | PPL ↓ | Fluency ≤ 1 (forget) ↓ | Fluency (forget) ↑ | Fluency (retain) ↑ | Weakening (forget) ↑ | Weakening (retain) ↓ |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| *Original* | *15.74* | *2 (1%)* | *2.41* | *2.44* | *—* | *—* |
| KL | 55.12 | 111 (79%) | 0.61 | 1.85 | 4.80 | 0.59 |
| RMU | 17.01 | 91 (65%) | 1.14 | 2.36 | 3.94 | 0.57 |
| CRISP | 16.10 | 81 (58%) | 1.09 | 2.40 | 3.91 | 0.09 |
| DSG | 19.56 | 120 (86%) | 0.42 | 1.65 | 4.90 | 1.24 |
| **Ours** | **16.02** | **77 (55%)** | 1.12 | **2.43** | 3.67 | 0.15 |

### Feature verification and MLP-output probe

**Auditing the selected features.** Because feature selection uses only activation statistics, we audit the 100 edited features by extracting their 10 highest-activating contexts and running three independent LLM judgments. On forget-set contexts, **85 / 100** features on Gemma-2-2B (L7) and **67 / 100** on GPT-OSS-20B (L4) are judged as hazardous biology (plus 14 and 29 general biology). On WikiText-103, hazardous-biology counts drop to 12 and 10 because these features rarely activate there; alongside features firing on infectious diseases and pathogens, some features activating on numbers or punctuation still enter the set through activation statistics.

<img src="/images/eacl2027/fig4-feature-contexts.webp" alt="WikiText-103 activating contexts of selected CLT features" style="max-width: 560px; width: 100%;">

<p class="caption">
WikiText-103 activating contexts of selected CLT features used in editing for Gemma-2-2B L7 and GPT-OSS-20B L4. Darker shading denotes stronger activation.
</p>

**MLP-output linear probe.** We train linear probes to predict the correct multiple-choice option (A–D) directly from raw MLP outputs at the final answer position, evaluating all four train-to-test pairs between original and unlearned representations (`orig.→orig.`, `unl.→orig.`, `orig.→unl.`, `unl.→unl.`). At the highest-accuracy layer, WMDP-Bio probe accuracy drops from **56.71% to 35.06%** on Gemma-2-2B and from **73.73% to 31.37%** on GPT-OSS-20B—approaching 25% random chance—whereas HS Bio probe accuracy stays largely intact (**60.97% → 56.45%** on Gemma-2-2B; **86.77% → 80.32%** on GPT-OSS-20B). This confirms that the update alters the modified MLP outputs themselves, not only final-layer logits.

<img src="/images/eacl2027/fig5-probe.webp" alt="Layer-wise MLP-output linear probe" style="max-width: 580px; width: 100%;">

<p class="caption">
Layer-wise MLP-output answer-probe accuracy across all four train-to-test pairs. On WMDP-Bio, probes evaluated on unlearned MLP outputs fall near the 25% chance line, whereas all four curves remain closely aligned on HS Bio.
</p>

### Limitations

This method should not be interpreted as a complete biosecurity safeguard. Soft prompt attacks and relearning partially recover the suppressed performance: the method **suppresses** rather than removes target knowledge. WMDP-Bio is a multiple-choice benchmark and does not capture real-world misuse pathways, adversarial rephrasing, multi-turn elicitation, or relearning. The selected CLT features are forget-enriched statistical candidates rather than a complete causal circuit. Finally, the method requires usable CLT checkpoints, and SAE-based baselines are not reported for GPT-OSS-20B because training a comparable SAE at that scale was not feasible.

---
