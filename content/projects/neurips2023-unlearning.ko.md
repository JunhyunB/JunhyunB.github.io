---
title: "Stochastic Unlearning with Knowledge Preserving Loss"
date: 2023-12-01
draft: false
tags: ["machine-unlearning", "privacy", "competition"]
summary: "NeurIPS 2023 Machine Unlearning Challenge — 8th / 1,121 teams"
ShowToc: false
ShowReadingTime: false
ShowShareButtons: false
hideMeta: true
cover:
  image: "/videos/neurips2023-unlearning.jpg"
  alt: "Stochastic Unlearning Distribution Overlap"
  hidden: true
---

{{< paper-header
  finding="삭제 대상 데이터를 다시 쓰지 않는 언러닝 방법을 제안했다. 일부 층을 무작위로 골라 초기화한 뒤, 남겨 둔 데이터에서 원래 모델의 출력을 재현하도록 학습하는 과정을 반복했다."
  venue="NeurIPS 2023 Competition"
  authors="Jaesin Ahn, Chaehyeon Lee, <strong>Jun-Hyun Bae</strong>, Junho Yim, Heechul Jung"
  affil="Kyungpook National University · LG Energy Solution"
  note="<strong>8th place out of 1,121 teams</strong> (final private leaderboard)"
  paper="https://www.kaggle.com/competitions/neurips-2023-machine-unlearning/writeups/forget-9th-place-solution-forget-set-free-approach"
  paperLabel="Writeup"
  competition="https://www.kaggle.com/competitions/neurips-2023-machine-unlearning"
>}}

{{< video src="/videos/neurips2023-unlearning.mp4" poster="/videos/neurips2023-unlearning.jpg" caption="한 번에 많은 층을 초기화하는 경우와 조금씩 초기화한 뒤 성능을 회복하는 과정을 반복하는 경우를 비교한다." >}}

## Overview

대회 과제는 얼굴로 연령대를 분류하는 모델에서 15명의 사진이 학습에 미친 영향을 줄이는 것이었다. 비교 기준은 이들의 사진을 제외하고 처음부터 다시 학습한 모델이었다. 제출한 알고리즘은 8시간 안에 512회 실행을 마쳐야 했다.

층을 초기화하면 보존해야 할 사진에 대한 예측도 달라질 수 있다. 그래서 원래 모델의 출력을 학습 목표로 삼았다. 초기화할 때마다 남겨 둔 사진에 가우시안 잡음을 더해 두 모델에 똑같이 입력하고, **지식 보존 손실**을 이용해 두 출력의 차이를 줄였다.

주최 측은 여러 번 실행해 얻은 예측값의 분포를 처음부터 다시 학습한 모델들의 예측 분포와 비교했다. 두 제출 방식 모두 공개 리더보드에서 기본 미세 조정 방식의 약 두 배에 해당하는 점수를 받았다.

![Overall Architecture](/images/neurips2023-unlearning/overall.webp)

<p class="caption">전체 아키텍처. (a) Retain set 이미지에 Gaussian noise 추가, (b) 무작위로 선택한 레이어를 재초기화(stochastic re-initialization), (c) 원본 모델과의 knowledge preserving loss 계산, (d) (a)–(c)를 $n$ cycle 반복.</p>

---

## Challenge

대회 과제는 비공개 얼굴 나이 추정 데이터셋(32×32 이미지 약 30,000장)으로 학습된 ResNet-18에서, 15명의 이미지로 이루어진 forget set의 영향을 지우는 것이다. 나머지 학습 데이터는 retain set이며, unlearning이 성공했다면 모델은 forget set 없이 처음부터 다시 학습한 모델(retrained model)과 구별되지 않아야 한다. 제출한 알고리즘은 서로 독립된 512회 실행을 8시간 안에 마쳐야 한다.

대회의 평가 메트릭은 단순한 정확도가 아닌 **분포 기반 unlearning quality**로, 다음과 같이 정의된다:

$$\text{Score} = \textcolor{#B84327}{F} \times \frac{\textcolor{#2A6F4E}{\mathrm{RA}_U}}{\textcolor{#2A6F4E}{\mathrm{RA}_R}} \times \frac{\textcolor{#1E4E79}{\mathrm{TA}_U}}{\textcolor{#1E4E79}{\mathrm{TA}_R}}$$

$F$는 forgetting quality, $\mathrm{RA}_U / \mathrm{RA}_R$은 retain accuracy 비율(unlearned vs retrained), $\mathrm{TA}_U / \mathrm{TA}_R$은 test accuracy 비율이다. $F$는 512회 독립 실행의 출력 분포를 재학습 모델의 분포와 비교해 계산한다. 따라서 retain/test 정확도가 같아도 실행 간 출력 분포가 다르면 점수가 달라질 수 있다.

---

## Method

### Stochastic Re-initialization

모델의 일부 레이어를 **랜덤으로 선택하여 re-initialize**한 뒤 retain set으로 fine-tune한다. Forget set의 gradient로 계산한 Fisher information matrix(FIM)의 대각 성분을 기준으로 재초기화할 파라미터를 고르는 방식이 직관적으로는 합리적이지만, 실제로는 점수가 더 낮았다. FIM 기반 선택은 매 실행마다 같은 파라미터를 고르므로 512회 실행의 출력 분포가 좁아져, retrained model의 분포와 잘 겹치지 않는 것으로 추정된다. 랜덤 선택은 이 다양성을 자연스럽게 확보한다.

FC layer와 projection-shortcut layer는 클래스/해상도 정보를 담고 있어 re-initialization 대상에서 제외한다.

### Knowledge Preserving Loss

Retain set에 대해서는 원본 모델의 출력을 재현하도록 MSE loss로 학습한다:

$$\mathcal{L}_{\mathrm{KP}} = \mathbb{E}\!\left[\left|\textcolor{#1E4E79}{f_O(\mathbf{I}'_R)} - \textcolor{#B84327}{f_U(\mathbf{I}'_R)}\right|^2\right]$$

Cross-entropy(0.0653)나 L1 loss(0.0326)보다 MSE loss(0.0680)가 가장 높은 점수를 기록한다.

### Gaussian Noise Augmentation

Retain set 이미지에 Gaussian noise를 추가하여 randomness를 확보하면서도 robust한 knowledge preserving 효과를 얻는다. Ablation에서는 $\sigma=0.1$이 최적($0.06532$)이며, $\sigma=0.05$($0.06333$) 및 $\sigma=0.15$($0.05907$)보다 우수하다. Vertical flip($0.02505$), random crop/cutout($0.00001$)은 점수가 급락하는 반면, Gaussian noise는 소폭의 개선을 가져온다. 최종 제출한 두 알고리즘은 $\sigma=0.01$을 사용한다.

### Forget-Remember Cycles

한 주기는 일부 층을 초기화하고 남은 데이터로 원래 출력을 복원하는 과정이다. 한 번에 초기화하는 비율을 10%에서 20%로 늘리면 점수가 0.0680에서 0.0656으로 떨어졌다. 비슷한 비율을 두 주기에 나누어 초기화했을 때는 0.0844를 기록했다. 다만 전체 학습량도 2에포크에서 4에포크로 늘어 주기 수만의 효과를 분리하기는 어렵다.

**알고리즘 하이퍼파라미터.** 1st 알고리즘은 3 cycles `[1, 2, 2]` epochs에 cosine learning rate scheduler(`init_lr=0.001`, `T_max=2`)를 사용한다. 2nd 알고리즘은 4 cycles `[2, 1, 1, 1]` epochs에 epoch별 학습률 `[0.0005, 0.001, 0.001, 0.001, 0.001]`을 사용한다. 두 알고리즘 모두 선택 풀에서 **6개 레이어를 복원 추출**(with replacement)한다. Gaussian noise는 평균 0, 표준편차 0.01의 분포에서 샘플링한다.

---

## Results

### Quantitative

아래 점수는 대회 public leaderboard 기준이며, Fine-tune은 주최 측이 제공한 starter code다.

| Model | Score |
|---|---|
| Negrad | 0.0001 (±0.0001) |
| Fine-tune (baseline) | 0.0464 (±0.0031) |
| 1st Algo. (ours) | 0.0939 (±0.0065) |
| 2nd Algo. (ours) | 0.0929 (±0.0051) |
| 1st Algo. (ours, best) | 0.1020 |
| **2nd Algo. (ours, best)** | **0.1024** |

### Ablation Study

각 구성 요소가 최종 점수에 미치는 영향을 단계별로 정리했다.

<p class="caption">핵심 구성 요소별 Ablation (중간 실험 점수).</p>

| 단계 | 설정 | Score |
|:---|:---|:---:|
| **Re-initialization** | Fine-tune (baseline) | 0.0496 |
| | + FIM-based Re-init | 0.0486 |
| | **+ Stochastic Re-init (random)** | **0.0617** |
| **Loss Function** | L1 Loss | 0.0326 |
| | CE Loss | 0.0653 |
| | **MSE Loss** | **0.0680** |
| **Forget–Remember Cycles** | 1 cycle (2 ep, 10%) | 0.0680 |
| | 1 cycle (2 ep, 20%) | 0.0656 |
| | 2 cycles (2–2 ep, ~20%) | 0.0844 |
| | **3 cycles (1–2–2 ep, ~30%)** | **0.0856** |
| **Selection Pool (~30%)** | None excluded | 0.0856 |
| | Exclude FC only | 0.0926 |
| | **Exclude FC & Projection-shortcut** | **0.0969** |

무작위 선택은 0.0617, FIM 기반 선택은 0.0486, 미세 조정만 한 경우는 0.0496을 기록했다. 세 주기를 반복한 설정의 점수는 0.0856이었다. 이 설정에서 완전연결층과 projection shortcut 층을 초기화 대상에서 제외하자 점수가 **0.0969**로 올랐다. 별도 비교에서는 층 단위로 선택한 경우가 0.0856, 개별 가중치 단위로 선택한 경우가 0.0575였다.

<p class="caption">Data Augmentation Ablation (10% Re-init, 3 ep 기준).</p>

| Input Data | Score |
|:---|:---:|
| Clean Image | 0.06172 |
| Vertical Flip | 0.02505 |
| Random Crop / Cutout | 0.00001 |
| + Gaussian Noise ($\sigma=0.05$) | 0.06333 |
| **+ Gaussian Noise ($\sigma=0.10$)** | **0.06532** |
| + Gaussian Noise ($\sigma=0.15$) | 0.05907 |

### Logit Distribution

Forget set과 retain set에서의 logit 분포를 비교하면, 제안 방법이 fine-tuning보다 retrained model의 분포에 더 가깝다. 대회 데이터셋은 비공개이므로 시각화에는 MUFAC 데이터셋을 사용했다.

<div class="figure-row figure-row--grid">
<figure>
<img src="/images/neurips2023-unlearning/ft_forget_output_histogram.png" alt="Fine-tune forget logits">
<figcaption>(a) Fine-tune</figcaption>
</figure>
<figure>
<img src="/images/neurips2023-unlearning/kag_sub_v1_forget_output_histogram.png" alt="Ours 1st algo forget logits">
<figcaption>(b) 1st Algo.</figcaption>
</figure>
<figure>
<img src="/images/neurips2023-unlearning/kag_sub_v2_forget_output_histogram.png" alt="Ours 2nd algo forget logits">
<figcaption>(c) 2nd Algo.</figcaption>
</figure>
</div>

<p class="caption">Forget set의 logit 분포(MUFAC). Fine-tune은 retrained model보다 오른쪽으로 치우쳐 있는 반면, 두 제안 알고리즘은 주된 분포가 retrained model과 더 잘 겹친다.</p>

<div class="figure-row figure-row--grid">
<figure>
<img src="/images/neurips2023-unlearning/ft_retain_output_histogram.png" alt="Fine-tune retain logits">
<figcaption>(a) Fine-tune</figcaption>
</figure>
<figure>
<img src="/images/neurips2023-unlearning/kag_sub_v1_retain_output_histogram.png" alt="Ours 1st algo retain logits">
<figcaption>(b) 1st Algo.</figcaption>
</figure>
<figure>
<img src="/images/neurips2023-unlearning/kag_sub_v2_retain_output_histogram.png" alt="Ours 2nd algo retain logits">
<figcaption>(c) 2nd Algo.</figcaption>
</figure>
</div>

<p class="caption">Retain set의 logit 분포(MUFAC). Fine-tune은 retrained model보다 오른쪽으로 치우치지만, 두 알고리즘은 retrained model과 대부분 겹친다.</p>

{{< paper-abstract >}}
Recently, machine unlearning has received considerable attention, in the context of responsible artificial intelligence and privacy regulations. This technical report introduces novel machine unlearning methods, such as stochastic re-initialization, knowledge preserving loss, Gaussian noise, and forget-remember cycle. We present successful unlearning results, validated in the NeurIPS 2023 Machine Unlearning Challenge, accompanied by visualizations of logit distributions and several interim experiments.
{{< /paper-abstract >}}
