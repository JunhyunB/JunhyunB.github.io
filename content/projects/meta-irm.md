---
title: "Meta-Learned Invariant Risk Minimization"
date: 2021-03-24
draft: false
tags: ["invariant-risk-minimization", "meta-learning", "out-of-distribution"]
summary: "arXiv 2021. Meta-learning for the bi-level objective of Invariant Risk Minimization, without assuming a linear classifier."
ShowToc: false
ShowReadingTime: false
ShowShareButtons: false
hideMeta: true
cover:
  image: "/videos/meta-irm.jpg"
  alt: "Meta-Learned Invariant Risk Minimization"
  hidden: true
---

{{< paper-header
  finding="We used meta-learning to optimize the two-level objective of Invariant Risk Minimization (IRM) with nonlinear classifiers. We adapt a predictor to each training environment and evaluate it in the others to learn which updates generalize."
  venue="arXiv 2021"
  authors="<strong>Jun-Hyun Bae</strong>, Inchul Choi, Minho Lee"
  affil="Kyungpook National University"
  paper="https://arxiv.org/abs/2103.12947"
>}}

{{< video src="/videos/meta-irm.mp4" poster="/videos/meta-irm.jpg" caption="Follow a training step downhill in one environment and see what it costs in the other." >}}

## Overview

In Colored MNIST, a digit’s color predicts its label more reliably than its shape in both training environments. The correlation reverses at test time. A model that relies on color can perform well throughout training and fail on the test set.

IRM seeks a representation for which the same classifier is optimal in every training environment. A common approximation, IRMv1, uses a fixed linear classifier to simplify this optimization. With limited data, its penalty can be small even when the model relies on color.

In meta-IRM, we adapt a copy of the predictor to each training environment and **evaluate it in the others**. The losses on those other environments guide the update to the original parameters. This lets us train a nonlinear predictor while preserving the two stages of the IRM objective.

When we halved the training data per environment, accuracy under the color shift fell by 2.1 percentage points for meta-IRM and 8.4 points for IRMv1. With two spurious features, color and a corner patch, meta-IRM reached 54.5% and IRMv1 fell to 13.4%.

![Meta-IRM Diagram](/images/meta-irm/grad.png)

<p class="caption">Conceptual diagram of meta-IRM. Parameters adapted to one environment ($\theta'_1$, $\theta'_2$) are evaluated in another, and their meta-loss gradients encourage a solution that depends less on the environment.</p>

---

## Method

### Meta-Learning Framework

We use Model-Agnostic Meta-Learning (MAML) to implement the two stages. The inner loop adapts the model parameters $\theta$ to one environment. The outer loop differentiates through that adaptation to reduce the loss in other environments. The two loops use disjoint environments for each adaptation, all drawn from the training set.

**Inner optimization**: Adapt model parameters to each training environment $e_i$:

$$\textcolor{#1E4E79}{\theta_i'} = \theta - \alpha \nabla_\theta R^{\textcolor{#1E4E79}{e_i}}(f_\theta)$$

**Meta-optimization**: Update $\theta$ using meta-losses computed from **different environments** $e_j$ with adapted parameters $\theta_i'$:

$$
\begin{aligned}
\theta &\leftarrow \theta - \beta \nabla_\theta \Bigl\{ \sum_i\!\sum_j\! \textcolor{#634294}{R^{e_j}(f_{\theta_i'})} + \textcolor{#A86A14}{\lambda\sigma} \Bigr\}, \\
e_j &\sim \mathcal{E}_{\mathrm{tr}} \setminus e_i
\end{aligned}
$$

{{< metairm-valley-widget >}}

![Learning Process](/images/meta-irm/schematic.webp)

<p class="caption">Schematic of the meta-IRM learning process. Model parameters $\theta$ are adapted to each training environment in the inner optimization, and the meta-loss of each adapted parameter set is computed on the other environments.</p>

### Auxiliary Standard Deviation Loss

An auxiliary loss based on the standard deviation $\sigma$ of meta-losses encourages **uniform performance** across all environments. This regularization improves training stability and convergence speed. $\lambda$ weights this auxiliary loss.

---

## Results

### Colored MNIST

Digits 0–4 and 5–9 form two classes, and labels are flipped with probability 0.25 (label noise), so digit shape alone can be right at most 75% of the time. Color is assigned by flipping the label with probability $p_e$: it agrees with the label 90% and 80% of the time in the training environments ($p_e=0.1, 0.2$), and the relation is reversed in the test environment ($p_e=0.9$). An ideal model that ignores color therefore reaches 75%.

<p class="caption">Test accuracy (%) on Colored MNIST. $p_e=0.9$ is the OOD environment (reversed color-label correlation).</p>

| Algorithm | $p_e=0.1$ | $p_e=0.2$ | $p_e=0.9$ (OOD) |
|:---|:---:|:---:|:---:|
| ERM | 88.6 ± 0.3 | 79.7 ± 0.6 | 16.4 ± 0.8 |
| IRMv1 | 71.4 ± 0.9 | 70.8 ± 1.0 | 66.9 ± 2.5 |
| MM-REx | 70.8 ± 1.5 | 70.4 ± 2.0 | 66.1 ± 4.9 |
| V-REx | 71.5 ± 0.8 | 71.1 ± 0.9 | 68.6 ± 1.2 |
| **meta-IRM (Ours)** | 70.9 ± 0.9 | 70.8 ± 1.0 | **70.4 ± 0.9** |
| *Random* | *50* | *50* | *50* |
| *ERM (grayscale)* | *72.6 ± 0.3* | *72.7 ± 0.3* | *73.0 ± 0.5* |
| *Optimal* | *75* | *75* | *75* |

Among the compared methods receiving colored inputs, meta-IRM has the highest OOD accuracy (70.4%) and a smaller run-to-run standard deviation than V-REx (68.6%), IRMv1 (66.9%), and MM-REx (66.1%). ERM (grayscale), with color removed in advance, is a separate reference at 73.0%. As the figure below shows, the predictions of meta-IRM stay invariant across the test environments, while the other methods degrade as the environment moves away from the training environments.

![Various Test Environments](/images/meta-irm/various_models.png)

<p class="caption">Accuracy across test environments ($p_e$ from 0.1 to 0.9).</p>

### Multi-Class Problem

IRMv1 still outperforms ERM in the test environment for $k=5$ and $k=10$, but its performance degrades as the number of classes increases. meta-IRM performs best at both.

<p class="caption">Train and test accuracy (%) on multi-class Colored MNIST ($k$=5, 10). ERM, IRMv1, and ERM (grayscale) results are cited from Choe et al. (2020).</p>

| Algorithm | # Classes | Train | Test (OOD) |
|:---|:---:|:---:|:---:|
| ERM | 5 | 95.2 ± 0.2 | 41.0 ± 0.6 |
| IRMv1 | 5 | 82.2 ± 0.4 | 62.0 ± 2.4 |
| **meta-IRM (Ours)** | **5** | 76.4 ± 1.4 | **74.0 ± 3.6** |
| *Random* | *5* | *20* | *20* |
| *ERM (grayscale)* | *5* | *73.2 ± 0.2* | *71.7 ± 0.4* |
| ERM | 10 | 92.6 ± 0.2 | 39.2 ± 0.9 |
| IRMv1 | 10 | 83.4 ± 0.5 | 58.6 ± 2.5 |
| **meta-IRM (Ours)** | **10** | 79.5 ± 0.6 | **73.4 ± 3.2** |
| *Random* | *10* | *10* | *10* |
| *ERM (grayscale)* | *10* | *73.2 ± 0.1* | *71.9 ± 0.5* |
| *Optimal* | — | *75* | *75* |

With ten classes, meta-IRM reaches 73.4% OOD accuracy, 14.8pp above IRMv1 (58.6%). The ERM (grayscale) reference is 71.9%. Mean accuracy is high for both five and ten classes, but run-to-run standard deviations are larger than in the two-class setting (3.6 and 3.2 versus 0.9).

### Insufficient Data

We evaluate how well IRM-family methods maintain performance when training data is halved (25,000 to 12,500 per environment).

<p class="caption">Test accuracy (%) with reduced training data (12,500 per environment).</p>

| Algorithm | $p_e=0.1$ | $p_e=0.2$ | $p_e=0.9$ (OOD) |
|:---|:---:|:---:|:---:|
| IRMv1 | 73.2 ± 1.6 | 71.7 ± 1.3 | 58.5 ± 2.5 |
| V-REx | 75.0 ± 0.8 | 73.4 ± 0.6 | 61.3 ± 1.4 |
| **meta-IRM (Ours)** | 70.6 ± 1.5 | 70.5 ± 1.6 | **68.3 ± 2.3** |
| *Optimal* | *75* | *75* | *75* |

When data is halved, IRMv1 drops from 66.9% to 58.5% (8.4pp), while meta-IRM drops from 70.4% to 68.3% (2.1pp). In this setting, meta-IRM better preserves OOD performance as data becomes scarce.

![Data Decrease](/images/meta-irm/data_decrease.webp)

<p class="caption">Effect of decreasing training data (25,000 → 12,500 → 6,250). Top to bottom: IRMv1, V-REx, meta-IRM. With less data, IRMv1 and V-REx start to follow ERM, while meta-IRM still makes invariant predictions as $p_e$ changes.</p>

### Two Spurious Features

This setting introduces 2 spurious correlations (color + patch) with only 2 training environments. IRMv1's theoretical guarantee requires more environments than spurious features, so it does not hold here, where the two numbers are equal.

| Algorithm | $p_e=0.1$ | $p_e=0.2$ | $p_e=0.9$ (OOD) |
|:---|:---:|:---:|:---:|
| IRMv1 | 93.5 ± 0.2 | 86.4 ± 0.3 | 13.4 ± 0.3 |
| V-REx | 93.6 ± 0.4 | 86.3 ± 0.3 | 13.5 ± 0.3 |
| **meta-IRM (Ours)** | 58.1 ± 3.1 | 56.8 ± 2.9 | **54.5 ± 4.0** |
| *Optimal* | *75* | *75* | *75* |

IRMv1 and V-REx perform well when correlations match the training environments, but fall to 13.4–13.5% when both correlations reverse. meta-IRM stays at a similar level across the three test environments (58.1%, 56.8%, and 54.5%), although its accuracy is lower than with color as the only spurious feature.

![Two Spurious Features](/images/meta-irm/2s.png)

<p class="caption">Test accuracy with two spurious features (color + patch) across environments.</p>

### PunctuatedSST-2 (NLP)

We test whether the findings on Colored MNIST carry over to NLP using PunctuatedSST-2, a sentiment analysis task where punctuation marks ("!" vs ".") serve as spurious features.

<p class="caption">PunctuatedSST-2 test accuracy (%). $\eta_e$ is the label noise rate.</p>

| Algorithm | $\eta_e$ | Test (OOD) |
|:---|:---:|:---:|
| ERM | 0.25 | 30.7 ± 1.5 |
| IRMv1 | 0.25 | 62.0 ± 1.9 |
| **meta-IRM (Ours)** | **0.25** | **62.2 ± 1.8** |
| *ERM (vanilla)* | *0.25* | *62.3 ± 0.5* |
| *Optimal* | *0.25* | *75* |
| ERM | 0 | 56.2 ± 2.9 |
| IRMv1 | 0 | 67.4 ± 1.4 |
| **meta-IRM (Ours)** | **0** | **73.0 ± 0.7** |
| *ERM (vanilla)* | *0* | *76.7 ± 2.7* |
| *Optimal* | *0* | *100* |

Without label noise ($\eta_e=0$), meta-IRM (73.0%) surpasses IRMv1 (67.4%) by 5.6pp and approaches the ERM (vanilla) reference (76.7%), trained on SST-2 without the punctuation spurious feature. With label noise ($\eta_e=0.25$), both meta-IRM (62.2%) and IRMv1 (62.0%) reach the level of ERM trained on vanilla SST-2 (62.3%), so the two methods are practically indistinguishable in this setting.

### Ablation Study

| Variant | $p_e=0.1$ | $p_e=0.9$ (OOD) |
|:---|:---:|:---:|
| w/o std. loss | 73.0 ± 0.8 | 64.2 ± 3.2 |
| First-order approx. | 62.6 ± 5.5 | 59.1 ± 6.3 |
| Same env. (inner = meta) | 89.3 ± 1.6 | 13.6 ± 6.6 |
| **meta-IRM (Full)** | 70.9 ± 0.9 | **70.4 ± 0.9** |
| *Optimal* | *75* | *75* |

The **same environment (inner = meta)** variant collapses to 13.6%, exhibiting an ERM-level failure. This shows that **assigning different environments to the inner and outer loops** is critical to learning invariant predictors. First-order approximation degrades both performance and stability due to the loss of second-order gradient information (59.1 ± 6.3%). Removing the standard deviation loss reduces OOD performance by 6.2pp and increases the run-to-run standard deviation (3.2 vs 0.9).

{{< paper-abstract >}}
Empirical Risk Minimization (ERM) based machine learning algorithms have suffered from weak generalization performance on data obtained from out-of-distribution (OOD). To address this problem, Invariant Risk Minimization (IRM) objective was suggested to find invariant optimal predictor which is less affected by the changes in data distribution. However, even with such progress, IRMv1, the practical formulation of IRM, still shows performance degradation when there are not enough training data, and even fails to generalize to OOD, if the number of spurious correlations is larger than the number of environments. In this paper, to address such problems, we propose a novel meta-learning based approach for IRM. In this method, we do not assume the linearity of classifier for the ease of optimization, and solve ideal bi-level IRM objective with Model-Agnostic Meta-Learning (MAML) framework. Our method is more robust to the data with spurious correlations and can provide an invariant optimal classifier even when data from each distribution are scarce. In experiments, we demonstrate that our algorithm not only has better OOD generalization performance than IRMv1 and all IRM variants, but also addresses the weakness of IRMv1 with improved stability.
{{< /paper-abstract >}}
