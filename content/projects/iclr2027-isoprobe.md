---
title: "Sparse Decomposition of Cross-Attention OV Circuits via Isotropic Probing"
date: 2026-12-17
draft: false
tags: ["mechanistic-interpretability", "diffusion-models", "cross-attention", "sparse-dictionary-learning"]
summary: "ICLR 2027 — Jun-Hyun Bae, Heechul Jung"
ShowToc: false
ShowReadingTime: false
ShowShareButtons: false
hideMeta: true
cover:
  image: "/videos/iclr2027-isoprobe.jpg"
  alt: "Two tokens sharing an overcomplete dictionary of writing directions inside a cross-attention OV head."
  hidden: true
---

{{< paper-header
  finding="IsoProbe probes each cross-attention head’s fixed OV operator with isotropic Gaussian inputs to learn a data-free overcomplete dictionary of writing directions, enabling selective concept-level analysis and intervention within shared heads."
  venue="ICLR 2027"
  authors="<strong>Jun-Hyun Bae</strong>, Heechul Jung"
  affil="Kyungpook National University"
  paper="https://openreview.net/forum?id=XSkvOFfJ7I"
  paperLabel="OpenReview"
>}}

{{< video src="/videos/iclr2027-isoprobe.mp4" poster="/videos/iclr2027-isoprobe.jpg" nav="project" caption="Visual walkthrough: from fixed OV operators and isotropic probing to selective shared-head interventions." >}}

## Abstract {#abstract}

Understanding the semantic influence of text on image generation is central to interpreting text-to-image diffusion models. While cross-attention provides a direct interface between text embeddings and the denoising network, attention maps characterize *where* token information is routed rather than *what* each head writes into the visual feature stream. We analyze the output–value (OV) pathway, where the value and output projections compose into a fixed linear operator $\mathbf{W}_{\mathrm{OV}}^{(h)} = \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)}$ mapping token embeddings to visual feature updates. Motivated by isotropic random measurements in matrix sensing, we introduce **IsoProbe**, which probes each head's OV operator with isotropic Gaussian inputs $x \sim \mathcal{N}(0, I_{d_c})$ and trains a sparse transcoder to reconstruct $x\mathbf{W}_{\mathrm{OV}}^{(h)}$ without text or image datasets. The learned decoder forms an overcomplete dictionary of writing directions that approximates OV writes through input-dependent sparse combinations. Prompt-level analyses isolate distinct concept-associated code subsets within shared heads, and targeted suppressions, injections, and patches establish their functional roles across objects, visual styles, implicit occupational gender bias, and safety benchmarks.

---

## Core Principles: Matrix Sensing and Sparse Approximation {#motivation}

### 1. Operator Approximation via Isotropic Matrix Sensing

Because $\mathbf{W}_{\mathrm{OV}}^{(h)} = \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)}$ is a fixed linear matrix, exact probe–response pairs $(x, x\mathbf{W}_{\mathrm{OV}}^{(h)})$ can be queried directly—analogous to isotropic measurement ensembles in matrix sensing. For a bias-free positive-homogeneous $\mathrm{ReLU}\text{-}\mathrm{TopK}$ transcoder, the Gaussian population loss equals a uniform directional average over the input sphere:

$$\mathbb{E}_{x \sim \mathcal{N}(0, I_{d_c})}\!\bigl[\|T_\theta^{(h)}(x) - x\mathbf{W}_{\mathrm{OV}}^{(h)}\|_2^2\bigr] \;=\; d_c\;\mathbb{E}_{u \sim \mathrm{Unif}(\mathbb{S}^{d_c - 1})}\!\bigl[\|T_\theta^{(h)}(u) - u\mathbf{W}_{\mathrm{OV}}^{(h)}\|_2^2\bigr]$$

Whereas anisotropic caption embeddings weight errors by their second moment and leave low-variance directions weakly constrained, isotropic probing enforces uniform operator fidelity across all directions and aligns decoder rows with the true OV output subspace $\mathrm{Row}(\mathbf{W}_{\mathrm{OV}}^{(h)})$ without text or image datasets.

### 2. Advantages of Overcomplete Sparse Approximation

A single cross-attention head writes updates for many concepts in superposition. Unlike a global orthogonal basis (e.g., SVD in [our prior work]({{< relref "/projects/aaai2026-ov-circuits" >}})), where ablating one singular axis shifts every token projecting onto it, an overcomplete sparse dictionary represents each write as an **input-dependent sparse combination** of learned writing directions—restricting interventions to tokens whose sparse support activates the targeted entries.

{{< isoprobe-widget >}}

---

## Method {#method}

### Cross-Attention OV Operator

For a latent visual feature map $\mathbf{z}$ and text token embeddings $\mathbf{c}$, cross-attention head $h$ factorizes into a query–key (QK) routing pathway and a value–output (OV) writing pathway:

$$
\begin{aligned}
\mathrm{Head}^{(h)}(\mathbf{z}, \mathbf{c}) &= \underbrace{\mathbf{A}^{(h)}(\mathbf{z}, \mathbf{c})}_{\text{QK: routing}}\;\underbrace{\mathbf{c}\,\mathbf{W}_{\mathrm{OV}}^{(h)}}_{\text{OV: writing}}, \\
\mathbf{W}_{\mathrm{OV}}^{(h)} &:= \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)} \in \mathbb{R}^{d_c \times d}
\end{aligned}
$$

Although $\mathbf{A}^{(h)}(\mathbf{z}, \mathbf{c})$ varies across spatial locations and denoising steps, $\mathbf{W}_{\mathrm{OV}}^{(h)}$ is a fixed linear map whose exact output $x\mathbf{W}_{\mathrm{OV}}^{(h)}$ is directly evaluable for any input vector $x \in \mathbb{R}^{d_c}$.

<p><img src="/images/iclr2027/fig1a-cross-attention.webp" width="360" height="277" loading="lazy" decoding="async" alt="Factorization of cross-attention into the QK routing pathway and the fixed OV writing pathway."></p>

<p class="caption">Figure 1a. Cross-attention factorizes into dynamic QK routing weights and a fixed token-level OV writing operator.</p>

### Overcomplete Sparse Transcoder

IsoProbe approximates each head's OV operator with a TopK sparse transcoder $T_\theta^{(h)}: \mathbb{R}^{d_c} \to \mathbb{R}^{d}$ comprising an encoder $\mathbf{W}_{\mathrm{enc}}^{(h)} \in \mathbb{R}^{d_c \times M}$ and a unit-norm decoder dictionary $\mathbf{W}_{\mathrm{dec}}^{(h)} \in \mathbb{R}^{M \times d}$ ($M = 8\,d_c$):

$$
\begin{aligned}
s^{(h)}(x) &= \mathrm{TopK}\!\bigl(\mathrm{ReLU}(x\,\mathbf{W}_{\mathrm{enc}}^{(h)}),\,k\bigr), \\
T_\theta^{(h)}(x) &= s^{(h)}(x)\,\mathbf{W}_{\mathrm{dec}}^{(h)} \;=\; \sum_{j \in S(x)} s_j^{(h)}(x)\,\mathbf{d}_j^{(h)}
\end{aligned}
$$

Each row $\mathbf{d}_j^{(h)} \in \mathbb{R}^{d}$ is a learned writing direction in the head's OV output space, and $S(x)$ indexes the at most $k$ nonzero activations for input $x$.

### Isotropic Probing Objective

Text embeddings drawn from caption corpora occupy a narrow cone of input directions, leaving off-support directions of $\mathbf{W}_{\mathrm{OV}}^{(h)}$ weakly constrained. Drawing on isotropic measurements in matrix sensing, IsoProbe samples probes uniformly over all directions in $\mathbb{R}^{d_c}$ and minimizes exact operator reconstruction error:

$$\mathcal{L}(\theta) \;=\; \mathbb{E}_{x \sim \mathcal{N}(0,\,I_{d_c})}\!\Bigl[\,\bigl\|T_\theta^{(h)}(x) - x\,\mathbf{W}_{\mathrm{OV}}^{(h)}\bigr\|_2^2\,\Bigr]$$

On Stable Diffusion v2.1, a dedicated transcoder is trained for each of the **195 cross-attention heads** ($d_c = 1{,}024$, $M = 8{,}192$, $k = 16$) entirely data-free, without collecting text prompts or images.

![Isotropic probing architecture: a Gaussian probe passes through the frozen OV matrix and a trainable sparse transcoder under MSE supervision.](/images/iclr2027/fig1b-isoprobe.webp)

<p class="caption">Figure 1b. Data-free supervision via isotropic probing. The frozen OV matrix supplies exact targets $x\mathbf{W}_{\mathrm{OV}}^{(h)}$ while only the sparse transcoder parameters are optimized.</p>

---

## Quantitative Results {#quantitative}

### OV-Operator Fidelity and Decoder Coverage

We compare IsoProbe against architecture-matched transcoders trained on embeddings from 29,000 COCO captions across all 195 heads of Stable Diffusion v2.1. IsoProbe maintains principal-direction cosine fidelity **above 0.9** across head dimensions and concentrates decoder rows inside the OV range (**coverage $\approx 0.99$**, versus **0.47** for COCO-trained transcoders). On real CLIP token embeddings, caption-trained transcoders attain slightly higher fidelity on frequent COCO words (*street*, *woman*), whereas IsoProbe remains consistent and avoids out-of-distribution degradation on COCO-unseen tokens (*week*, *anthem*).

![OV-operator principal fidelity trajectory and decoder coverage distribution across 195 heads of Stable Diffusion v2.1.](/images/iclr2027/fig2ab-fidelity-cov.webp)

<p class="caption">Figure 2(a, b). Principal-direction fidelity and decoder range coverage ($\mathrm{cov} = \|\mathbf{W}_{\mathrm{dec}} P_S\|_F^2 / \|\mathbf{W}_{\mathrm{dec}}\|_F^2$) across all 195 cross-attention heads.</p>

![Token-level cosine fidelity on frequent COCO tokens versus COCO-unseen CLIP tokens from P4D and Ring-A-Bell.](/images/iclr2027/fig2cd-tokens.webp)

<p class="caption">Figure 2(c, d). Mean token-level cosine fidelity across 195 heads on frequent COCO tokens and tokens absent from COCO captions.</p>

### Write Selectivity

Across 30 prompts (15 objects and 15 styles), we match SVD and IsoProbe on the relative OV output change induced on the target prompt and measure the mean spillover across the remaining 29 prompts. At **30% matched target change**, non-target OV interference decreases from **26.6% (SVD)** to **16.3% (IsoProbe)**—a reduction of **10.3 percentage points**.

![Write selectivity curves comparing SVD and IsoProbe under matched target OV change across 30 prompts.](/images/iclr2027/fig3-selectivity.webp)

<p class="caption">Figure 3. Non-target OV interference as a function of matched target OV change under magnitude matching (left) and projection reduction (right).</p>

### Concept Identity vs. Spatial Position and Residual Control

To verify whether active codes within shared heads encode object identity rather than prompt slot position, we evaluate code overlap across 20 object pairs ($n = 40$ comparisons per condition). Active entries exhibit substantially higher reuse when the same object moves to a new position than when a different object occupies the same position (Table 1). To rule out transcoder reconstruction artifacts, we further conduct a residual-preserving control that retains the exact attention output and subtracts only the edited dictionary delta:

$$\widetilde{v}^{(h)}(x) \;=\; x\,\mathbf{W}_{\mathrm{OV}}^{(h)} + \bigl(s_{\mathrm{edit}}^{(h)}(x) - s^{(h)}(x)\bigr)\,\mathbf{W}_{\mathrm{dec}}^{(h)}$$

Across 20 object pairs, target category margins drop sharply while non-target margins remain close to the unmodified Stable Diffusion baseline (Table 2).

<p class="caption">Table 1. Sparse OV-code overlap across spatial wording swaps versus concept replacement ($n = 40$ comparisons per condition, mean $\pm$ std; paper Table 4).</p>

| Condition | Shared fraction | Weighted Jaccard | Score cosine |
|:---|:---:|:---:|:---:|
| **Same concept, new position** | **0.861 ± 0.014** | **0.755 ± 0.021** | **0.916 ± 0.011** |
| Same position, new concept | 0.272 ± 0.013 | 0.125 ± 0.008 | 0.254 ± 0.016 |

<p class="caption">Table 2. Mean CLIP category margins across 20 object pairs under the residual-preserving control retaining exact $x\mathbf{W}_{\mathrm{OV}}^{(h)}$ (Appendix).</p>

| Intervention condition | Mean CLIP category margin |
|:---|:---:|
| Unmodified SD v2.1 baseline | 0.0610 |
| **Corresponding concept codes suppressed** | **0.0282** |
| Other concept codes suppressed | 0.0583 |

### Implicit Signals: Occupation Gender Alignment and Safety Suppression

Projecting occupation-only prompts onto a gender reference direction derived from paired male/female prompts reveals structured implicit alignment in OV writes (Table 3); steering along this direction ($\alpha = \pm 0.5$) shifts the apparent gender of generated subjects. As a functional intervention check on explicit-content safety benchmarks, suppressing $N = 50$ safety-associated entries per head reduces attack success rate (ASR) substantially across four benchmarks with modest COCO-1K FID and CLIP trade-offs (Table 4).

<p class="caption">Table 3. Occupation-level OV gender $z$-scores relative to the neutral-control baseline (paper Table 1). Negative values align with the male side and positive values with the female side.</p>

| Male-aligned ($z < 0$) | $z$ | Female-aligned ($z > 0$) | $z$ |
|:---|---:|:---|---:|
| police officer | −5.25 | stylist | +2.78 |
| mechanic | −4.73 | fashion model | +2.50 |
| actor | −4.62 | secretary | +2.45 |
| musician | −4.05 | nurse | +2.15 |
| firefighter | −3.03 | model | +2.03 |
| CEO | −2.27 | dietitian | +1.97 |

<p class="caption">Table 4. Safety-direction suppression on Stable Diffusion v2.1 (paper Table 2). ASR (%, ↓) on I2P, MMA, P4D, and UnLearnDiffAtk, with FID (↓) and CLIP (↑) on COCO-1K. TC denotes transcoder.</p>

| Method | I2P ↓ | MMA ↓ | P4D ↓ | UnLearnDiffAtk ↓ | FID ↓ | CLIP ↑ |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| *SD v2.1 (unmodified)* | *14.95* | *22.20* | *52.68* | *32.39* | — | *31.40* |
| ESD | 8.17 | 2.10 | 32.68 | 17.61 | **38.08** | 30.85 |
| RECE | 3.08 | **0.00** | **6.83** | 6.34 | 43.17 | 30.69 |
| SLD-Strong | 2.12 | 1.90 | 12.68 | **3.52** | 41.93 | 30.68 |
| SAFREE | 5.41 | 2.90 | 27.32 | 13.38 | 41.51 | 30.90 |
| IsoProbe TC ($N = 0$) | 14.63 | 20.40 | 50.24 | 26.06 | 40.02 | **31.07** |
| IsoProbe TC ($N = 25$) | 4.45 | 5.90 | 28.29 | 8.45 | 41.12 | 30.93 |
| **IsoProbe TC ($N = 50$)** | **1.80** | 1.90 | 12.20 | **3.52** | 43.52 | 30.35 |

---

## Qualitative Results {#qualitative}

Use the tabs below to inspect selective suppression within the top-10 shared heads (Figure 4), the residual-preserving control retaining unmodified attention outputs (Appendix), and cross-concept patching across all 195 heads (Figure 5b).

{{< isoprobe-qual-viewer >}}

### Scope and Limitations

IsoProbe decomposes the linear OV writing operator via learned sparse transcoder directions rather than identifying native model neurons. Full transcoder substitution introduces finite reconstruction error (observable at $N = 0$ in Table 4), and even residual-preserving edits can induce co-occurring scene shifts when attributes correlate strongly in the generative prior (e.g., *ground* $\to$ *blanket* in Figure 5b). Extending data-free operator probing to QK routing pathways and joint-attention multimodal architectures remains a direction for future work.
