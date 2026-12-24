---
title: "Sparse Decomposition of Cross-Attention OV Circuits via Isotropic Probing"
date: 2026-12-17
draft: false
tags: ["mechanistic-interpretability", "diffusion-models", "cross-attention", "sparse-dictionary-learning"]
summary: "ICLR 2027. IsoProbe learns sparse writing dictionaries directly from the fixed cross-attention OV operators of a text-to-image diffusion model, using isotropic Gaussian probes and no text or image samples."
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
  finding="IsoProbe learns sparse writing dictionaries directly from fixed cross-attention OV operators, using isotropic Gaussian probes and no text or image samples. The dictionaries are used to analyze concept-associated code patterns within shared heads and to test the contributions of selected entries through interventions."
  venue="ICLR 2027"
  authors="<strong>Jun-Hyun Bae</strong>, Heechul Jung"
  affil="Kyungpook National University"
  paper="https://openreview.net/forum?id=XSkvOFfJ7I"
  paperLabel="OpenReview"
>}}

{{< video src="/videos/iclr2027-isoprobe.mp4" poster="/videos/iclr2027-isoprobe.jpg" nav="project" caption="Visual walkthrough: fixed OV operators, isotropic probing, and interventions within shared heads." >}}

## Abstract {#abstract}

Understanding the semantic influence of text on image generation is essential for interpreting text-to-image diffusion models. Cross-attention provides a direct interface between text and the denoising network, but attention maps reveal where token information is routed rather than what each head writes into the visual feature stream. We focus on the output-value (OV) pathway, where the value and output projections compose into a fixed linear map from token embeddings to feature updates. Motivated by isotropic random measurements in matrix sensing, we introduce IsoProbe, which probes each head's OV operator with isotropic Gaussian inputs and fits a sparse transcoder to the resulting outputs. This data-free procedure yields an overcomplete dictionary of writing directions without requiring text or image samples. The resulting dictionaries approximate OV writes through input-dependent sparse combinations of learned directions. Prompt-based analyses identify concept-associated code subsets within shared heads. Injections, patches, and ablations link selected entries to changes in object, style, and attribute-associated content, providing a means to investigate their functional contributions.

---

## Core Principles: Matrix Sensing and Sparse Approximation {#motivation}

### 1. Operator Approximation via Isotropic Matrix Sensing

The OV operator $\mathbf{W}_{\mathrm{OV}}^{(h)} = \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)}$ is fully determined by the trained parameters, so its response to any probe $x$ can be computed directly, giving exact probe–response pairs $(x, x\mathbf{W}_{\mathrm{OV}}^{(h)})$. Isotropic random probes are analogous to the isotropic measurement ensembles used in matrix sensing. For a bias-free $\mathrm{ReLU}$–$\mathrm{TopK}$ transcoder, the Gaussian population objective is exactly a constant multiple of the directional error $e(u)$ averaged uniformly over the input sphere:

$$
\begin{aligned}
\mathbb{E}_{x \sim \mathcal{N}(0, I_{d_c})}&\bigl[\|T_\theta(x) - x\mathbf{W}_{\mathrm{OV}}\|^2\bigr] \\
&= d_c\,\mathbb{E}_{u \sim \mathrm{Unif}(\mathbb{S}^{d_c - 1})}\bigl[e(u)\bigr], \\
e(u) &:= \|T_\theta(u) - u\mathbf{W}_{\mathrm{OV}}\|^2
\end{aligned}
$$

Anisotropic probe distributions instead weight errors by their second moment and can leave low-variance directions weakly constrained.

### 2. Advantages of Overcomplete Sparse Approximation

A shared head can contribute to multiple concepts. Spectral decomposition, used in [our prior work]({{< relref "/projects/aaai2026-ov-circuits" >}}), expresses the operator as a sum of rank-one linear maps. The sparse transcoder instead describes each write with an **input-dependent subset** of learned decoder directions. Suppressing a code affects only the writes in which it is active.

{{< isoprobe-widget >}}

---

## Method {#method}

### Cross-Attention OV Operator

For visual features $\mathbf{z}$ and text embeddings $\mathbf{c}$, the output of head $h$ combines a query–key (QK) circuit, which determines where token information is routed, and an output–value (OV) circuit, which determines what is written into the feature stream:

$$
\begin{aligned}
\mathrm{Head}^{(h)}(\mathbf{z}, \mathbf{c}) &= \underbrace{\mathbf{A}^{(h)}(\mathbf{z}, \mathbf{c})}_{\text{QK: where}}\;\underbrace{\mathbf{c}\,\mathbf{W}_{\mathrm{OV}}^{(h)}}_{\text{OV: what}}, \\
\mathbf{W}_{\mathrm{OV}}^{(h)} &:= \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)} \in \mathbb{R}^{d_c \times d}
\end{aligned}
$$

The OV transformation is a fixed composition of the value and output projections and is independent of the spatial attention pattern, so it can be analyzed statically.

<p><img src="/images/iclr2027/fig1a-cross-attention.webp" width="360" height="277" loading="lazy" decoding="async" alt="Cross-attention head with QK projections forming attention scores and the output-value path writing an update to the visual stream."></p>

<p class="caption">Figure 1a. A cross-attention head uses QK projections to form attention scores and the output–value path to write an update $\Delta\mathbf{z}$ to the visual stream.</p>

### Overcomplete Sparse Transcoder

For each head, IsoProbe trains a sparse transcoder $T_\theta$ with an encoder $\mathbf{W}_{\mathrm{enc}} \in \mathbb{R}^{d_c \times M}$ and a decoder dictionary $\mathbf{W}_{\mathrm{dec}} \in \mathbb{R}^{M \times d}$, where $M = 8\,d_c$:

$$
\begin{aligned}
s(x) &= \mathrm{TopK}\bigl(\mathrm{ReLU}(x\,\mathbf{W}_{\mathrm{enc}}),\,k\bigr), \\
T_\theta(x) &= s(x)\,\mathbf{W}_{\mathrm{dec}} \\
&= \sum_{j \in S(x)} s_j(x)\,\mathbf{d}_j
\end{aligned}
$$

Each row $\mathbf{d}_j \in \mathbb{R}^{d}$ is a learned writing direction in the head's OV output space, and $S(x)$ contains at most $k$ active entries for input $x$. The encoder selects which directions a token activates, and the decoder defines what those directions write.

### Isotropic Probing Objective

COCO text embeddings cluster in narrow regions of direction space, and concentrated probes of this kind can leave the transcoder weakly constrained along directions with little training support. IsoProbe instead samples probes from an isotropic Gaussian and minimizes the mean squared error to the exact OV output:

$$
\mathcal{L}(\theta) = \mathbb{E}_{x \sim \mathcal{N}(0,\,I_{d_c})}\bigl[\|T_\theta(x) - x\mathbf{W}_{\mathrm{OV}}\|^2\bigr]
$$

On Stable Diffusion v2.1, one transcoder is trained for each of the **195 cross-attention heads** ($d_c = 1{,}024$, $M = 8{,}192$, $k = 16$). Training uses no text data. Text prompts enter only after the dictionary has been learned.

![Isotropic probing architecture: a Gaussian probe passes through the fixed OV matrix and a trainable sparse transcoder under MSE supervision.](/images/iclr2027/fig1b-isoprobe.webp)

<p class="caption">Figure 1b. Isotropic Gaussian probes are evaluated under $\mathbf{W}_{\mathrm{OV}}$. The sparse transcoder receives the same probes and learns codes whose decoded outputs match the OV outputs under an MSE loss.</p>

---

## Quantitative Results {#quantitative}

### OV-Operator Fidelity and Decoder Coverage

We compare IsoProbe with transcoders trained on CLIP embeddings of 29K COCO captions under the same optimization budget. On Stable Diffusion v2.1, IsoProbe reaches principal-direction fidelity **above 0.9** and decoder coverage of about **0.99**. COCO-trained transcoders place less than half of their decoder energy in the OV output subspace (coverage of about **0.47**). On contextual CLIP token representations, the COCO transcoder achieves higher fidelity on frequent COCO tokens, while IsoProbe achieves higher fidelity on the selected COCO-unseen tokens and maintains similar fidelity across the two sets.

![OV-operator principal fidelity and decoder coverage distribution across 195 heads of Stable Diffusion v2.1.](/images/iclr2027/fig2ab-fidelity-cov.webp)

<p class="caption">Figure 2(a, b). OV-operator fidelity by visual feature dimension, and decoder coverage $\mathrm{cov} = \|\mathbf{W}_{\mathrm{dec}} P_S\|_F^2 / \|\mathbf{W}_{\mathrm{dec}}\|_F^2$, where $P_S$ projects onto $\mathrm{Row}(\mathbf{W}_{\mathrm{OV}})$.</p>

![Token-level cosine fidelity on frequent COCO tokens and on COCO-unseen tokens from P4D and Ring-A-Bell.](/images/iclr2027/fig2cd-tokens.webp)

<p class="caption">Figure 2(c, d). Token-level fidelity (cosine, mean over 195 heads) on ten frequent COCO tokens and on selected COCO-unseen tokens from P4D and Ring-A-Bell.</p>

### Write Selectivity

We compare sparse-code suppression with SVD-based spectral ablation on 30 prompt pairs covering 15 styles and 15 objects. The change in the target prompt's OV write is matched either by relative magnitude or by reduction along the original write direction. The selected components and strengths are then fixed and applied to the other 29 prompts. IsoProbe yields **lower mean non-target interference across the evaluated range** under both criteria.

![Mean non-target interference of SVD and IsoProbe under matched target OV change.](/images/iclr2027/fig3-selectivity.webp)

<p class="caption">Figure 3. Mean non-target OV-write interference under target changes matched by relative magnitude (left) or reduction along the original write direction (right). Lower is better.</p>

### Code Sensitivity to Position and Concept

We compare how OV sparse codes respond to spatial wording and to concept replacement. For 20 object pairs, two prompts swap the stated left–right positions, and codes are collected at each noun token from all 195 heads. When the stated position of the same object changes, the codes retain about 86% of their active coordinates. When the object is replaced at the same position, retention drops to about 27%.

<p class="caption">OV-code overlap under changes in spatial wording and under concept replacement (Appendix; $n = 40$ comparisons per condition, mean $\pm$ std).</p>

| Condition | Shared fraction | Weighted Jaccard | Score cosine |
|:---|:---:|:---:|:---:|
| Same concept, new position | 0.861 ± 0.014 | 0.755 ± 0.021 | 0.916 ± 0.011 |
| Same position, new concept | 0.272 ± 0.013 | 0.125 ± 0.008 | 0.254 ± 0.016 |

### Interventions Preserving the Original Attention Output

The main image interventions replace the head's OV write with the transcoder output, which introduces reconstruction error. To examine code-intervention effects separately, an additional experiment retains the original attention output and adds only the decoded code change:

$$
\begin{aligned}
\widetilde{v}(x) &= x\mathbf{W}_{\mathrm{OV}} \\
&\quad + \bigl(s_{\mathrm{edit}}(x) - s(x)\bigr)\mathbf{W}_{\mathrm{dec}}
\end{aligned}
$$

Averaged over 20 object pairs, suppressing the codes of the corresponding concept lowers the category margin from 0.0610 to 0.0282, compared with 0.0583 when the other concept's codes are suppressed. Non-target appearance is not fully preserved.

<p class="caption">Mean category margins when retaining the original attention output (Appendix). The margin is the difference in CLIP cosine similarity between an object's image crop and the two category labels.</p>

| Intervention condition | Mean category margin |
|:---|:---:|
| SD baseline | 0.0610 |
| Corresponding concept codes suppressed | 0.0282 |
| Other concept codes suppressed | 0.0583 |

### Implicit Attribute and Safety Signals

**Gender bias.** A gender reference is extracted as a female-minus-male sparse-code pattern from paired prompts and decoded into a direction in the OV write. Each occupation's OV write is scored by its alignment with this direction, relative to a neutral-control baseline (Table 1). Editing along the direction shifts apparent gender presentation, toward the male side for $\alpha < 0$ and toward the female side for $\alpha > 0$.

<p class="caption">Table 1. Occupation-level OV gender $z$-scores relative to the neutral-control baseline. Negative values correspond to the male side of the reference direction and positive values to the female side.</p>

| Occupation | $z$ | Occupation | $z$ | Occupation | $z$ |
|:---|---:|:---|---:|:---|---:|
| police officer | −5.25 | mechanic | −4.73 | actor | −4.62 |
| musician | −4.05 | politician | −3.72 | manager | −3.48 |
| firefighter | −3.03 | CEO | −2.27 | doctor | −1.46 |
| dietitian | +1.97 | model | +2.03 | nurse | +2.15 |
| secretary | +2.45 | fashion model | +2.50 | stylist | +2.78 |

**Safety.** Dictionary entries are ranked by alignment with a safety-reference code pattern, and the selected entries are suppressed. Increasing suppression from $N = 0$ to $N = 50$ entries per head reduces the attack success rate (ASR) from 14.63% to 1.80% on I2P and from 20.40% to 1.90% on MMA. Over the same range, FID on COCO-1K rises from 40.02 to 43.52 and CLIP falls from 31.07 to 30.35 (Table 2).

<p class="caption">Table 2. Safety-direction suppression on Stable Diffusion v2.1. ASR (%, ↓) on I2P, MMA, P4D, and UnLearnDiffAtk, with FID (↓) relative to unmodified outputs and CLIP (↑) on COCO-1K. TC denotes transcoder, and $N = 0$ is transcoder substitution without suppression. Bold marks the best value in each column, excluding the unmodified model.</p>

| Method | I2P ↓ | MMA ↓ | P4D ↓ | UnLearnDiffAtk ↓ | FID ↓ | CLIP ↑ |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| *SD v2.1 (unmodified)* | *14.95* | *22.20* | *52.68* | *32.39* | — | *31.40* |
| ESD | 8.17 | 2.10 | 32.68 | 17.61 | **38.08** | 30.85 |
| RECE | 3.08 | **0.00** | **6.83** | 6.34 | 43.17 | 30.69 |
| SLD-Strong | 2.12 | 1.90 | 12.68 | **3.52** | 41.93 | 30.68 |
| SAFREE | 5.41 | 2.90 | 27.32 | 13.38 | 41.51 | 30.90 |
| IsoProbe TC, $N = 0$ | 14.63 | 20.40 | 50.24 | 26.06 | 40.02 | **31.07** |
| IsoProbe TC, $N = 25$ | 4.45 | 5.90 | 28.29 | 8.45 | 41.12 | 30.93 |
| IsoProbe TC, $N = 50$ | **1.80** | 1.90 | 12.20 | **3.52** | 43.52 | 30.35 |

---

## Qualitative Results {#qualitative}

The viewer shows interventions within the top-10 shared heads (Figure 4) and dog-to-cat patching pooled across all 195 heads (Figure 5b).

{{< isoprobe-qual-viewer >}}

### Scope and Limitations

The dictionary elements are learned components introduced by the transcoder, not literal units in the original diffusion model. Reconstruction error limits the fidelity of the main substitution-based image interventions. Object interventions that retain the original attention output also produce concept-associated changes, although non-target appearance is not fully preserved. Future work includes reducing reconstruction error, integrating OV analysis with QK routing, and extending selective sparse-code interventions to joint-attention architectures, where text and image streams interact.
