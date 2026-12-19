---
title: "Adaptive Bias Discovery for Learning Debiased Classifier"
date: 2024-12-01
draft: false
tags: ["debiasing", "spurious-correlations", "out-of-distribution"]
summary: "ACCV 2024 — Jun-Hyun Bae, Minho Lee, Heechul Jung"
ShowToc: false
ShowReadingTime: false
ShowShareButtons: false
hideMeta: true
cover:
  image: "/videos/accv2024-abd.jpg"
  alt: "Adaptive Bias Discovery"
  hidden: true
---

{{< paper-header
  finding="Adaptive Bias Discovery(ABD)는 편향에 대한 사전 정보 없이도 여러 편향을 찾아 완화한다. 매 단계에서 현재 분류기를 바탕으로 보조 모델을 학습하고, 그 예측 결과에 따라 학습 데이터를 다시 묶어 그룹별 가중치를 조정한다."
  venue="ACCV 2024"
  authors="<strong>Jun-Hyun Bae</strong>, Minho Lee, Heechul Jung"
  affil="Kyungpook National University"
  paper="https://openaccess.thecvf.com/content/ACCV2024/html/Bae_Adaptive_Bias_Discovery_for_Learning_Debiased_Classifier_ACCV_2024_paper.html"
>}}

{{< video src="/videos/accv2024-abd.mp4" poster="/videos/accv2024-abd.jpg" caption="모델의 오답을 따라가며 색에 가려져 있던 패치의 영향이 드러나는 과정을 살펴본다." >}}

## Overview

학습 데이터에 정답을 쉽게 맞힐 수 있는 단서가 여럿 있으면, 편향을 찾기 위해 학습한 모델도 가장 쉬운 단서 하나에만 의존할 수 있다. 이 모델의 예측으로 학습 예시를 한 번만 나누면 분류기가 다른 단서에 의존하기 시작해도 처음 정한 그룹은 그대로 남는다.

ABD는 **분류기가 바뀔 때마다 편향을 다시 찾는다**. 현재 분류기의 가중치에서 출발해 보조 모델을 짧게 학습한 뒤, 보조 모델이 맞힌 예시와 틀린 예시를 두 그룹으로 나눈다. 평균 손실이 더 큰 그룹에 높은 가중치를 주어 분류기를 업데이트하고, 이 분류기에서 다음 단계의 보조 모델을 학습한다.

Colored MNIST에서는 보조 모델의 오답에서 먼저 숫자의 색에 대한 편향이 드러났고, 이후에는 모서리 패치의 영향이 나타났다. 두 문장의 관계를 판별하는 MultiNLI에서도 처음에는 부정어의 유무가, 나중에는 두 문장에 공통으로 쓰인 단어의 비율이 오답과 관련이 있었다.

![ABD Framework](/images/accv2024/method.webp)

<p class="caption">
ABD 프레임워크 개요. 두 가지 편향(Bias1, Bias2)와 두 학습 스텝을 예로 들었다. Bias1은 Bias2보다 신경망이 더 쉽게 학습하는 단순한 특징이며, 보조 모델을 debiased 파라미터에서 출발시켜 아직 발견되지 않은 편향에 집중하게 한다.
</p>

---

## Method

ERM으로 학습된 모델은 학습 데이터에서만 유효한 상관관계(spurious correlation)에 의존할 수 있다. Group DRO는 주어진 그룹 중 손실이 큰 그룹에 집중하므로, 어떤 그룹을 정의하느냐가 중요하다. PI·JTT처럼 별도로 학습한 biased model로 데이터를 나누는 접근은 그 모델이 가장 두드러진 편향만 포착하면, 나머지 편향을 놓칠 수 있다.

ABD는 편향 발견과 완화, 두 단계를 번갈아 반복한다. 먼저 현재 파라미터 $\theta$에서 gradient descent로 bias-adapted 파라미터 $\phi = \theta - \alpha \nabla_\theta \mathcal{L}(f_\theta)$를 얻는다(식은 한 스텝이지만 여러 스텝도 가능하며, Colored MNIST 실험에서는 세 스텝을 사용했다). 쉬운 특징을 빠르게 배우는 경향을 이용해 편향에 민감한 보조 모델을 만드는 것이다. $f_\phi$가 맞힌 샘플을 $G^\odot$, 틀린 샘플을 $G^\otimes$으로 나눈다. 이 그룹은 편향 정렬·상충 여부의 **대리 지표**이며, 실제 편향 annotation을 관측한 것은 아니다.

다음으로 두 그룹의 손실을 $f_\phi$로 계산해 가중합한 목적함수를 최소화하도록 $\theta$를 업데이트한다.

$$J(\theta) = \textcolor{#1E4E79}{a\,\mathcal{L}_{G^\odot}(f_\phi)} + \textcolor{#B84327}{b\,\mathcal{L}_{G^\otimes}(f_\phi)}, \qquad \theta \leftarrow \theta - \beta \nabla_\theta J(\theta)$$

그룹 가중치 $a$와 $b = 1 - a$는 두 그룹 손실에 temperature $\tau$를 적용한 softmax로 정한다(online group DRO). $\tau$가 크면 두 그룹의 평균 손실에 비슷한 가중치를 주고, $\tau \ll 1$이면 손실이 더 큰 그룹에 집중한다. $\theta$에 대한 gradient는 $\phi$를 거쳐 계산하며, MAML처럼 1차 근사를 쓴다.

$\phi$는 매 스텝 갱신된 $\theta$에서 다시 만들어진다. 한 편향에 대한 의존도가 낮아지면 보조 모델이 포착하는 편향도 달라질 수 있다. Colored MNIST에서는 Color 다음 Patch가, MultiNLI에서는 Negation 다음 Overlap이 드러나는 과정을 관찰했다.

아래 GradCAM 시각화에서 biased model $f_\phi$의 attention은 학습이 진행됨에 따라 다른 영역으로 옮겨 간다. ABD가 학습 중에 여러 편향을 적응적으로 찾아간다는 점을 시각적으로 보여준다.

![Biased Model Evolution](/images/accv2024/inner_vis2_compressed.webp)

<p class="caption">
MetaShift 테스트 이미지에 대한 ERM 모델과 ABD의 biased model $f_\phi$의 GradCAM 시각화. 학습 epoch이 진행되면서 $f_\phi$가 주목하는 영역이 계속 바뀐다.
</p>

### 이론적 분석

Theorem 1은 전체 그룹 집합 $\mathcal{G}$의 worst-case risk와, 일부 그룹 $\mathcal{G}' \sim \mathcal{B}$만 선택했을 때의 기대 worst-case risk를 비교한다. $\theta$를 고정하고 모든 비어 있지 않은 그룹 부분집합이 같은 확률로 선택된다고 가정하면, 두 risk의 차이는 다음과 같이 제한된다.

$$\text{Gap}(\theta) \le \frac{2^{m-1}-1}{2^{m}-1}\,\textcolor{#B84327}{\Delta(\theta)}, \qquad \textcolor{#B84327}{\Delta(\theta)} = \max_{g \in \mathcal{G}} \mathcal{L}_g(f_\theta) - \min_{g \in \mathcal{G}} \mathcal{L}_g(f_\theta)$$

여기서 $m$은 그룹 수, $\Delta(\theta)$는 그룹 간 손실의 최대 차이며, 각 부분집합의 선택 확률은 $1/(2^m-1)$이다. 증명은 [보충자료](https://openaccess.thecvf.com/content/ACCV2024/supplemental/Bae_Adaptive_Bias_Discovery_ACCV_2024_supplemental.pdf)에 있다.

---

## Results

### Colored MNIST — 복수 편향 처리

편향이 Color 하나일 때와 Color + Patch 둘 다 존재할 때를 비교한다.

<p class="caption">
OOD test accuracy (%, 5회 평균). 편향이 하나일 때와 둘 다 존재할 때의 비교. 이 표의 Group DRO에는 명시적인 편향 정보를 제공하지 않는다.
</p>

| Algorithm | Color (OOD) | Color & Patch (OOD) |
|:---|:---:|:---:|
| ERM | 16.4 | 14.0 |
| IRM | 66.9 | 13.4 |
| Group DRO | 13.6 | 14.1 |
| PI | 70.2 | 15.3 |
| **ABD (Ours)** | **70.7** | **62.3** |
| *Optimal* | *75.0* | *75.0* |

PI는 Color만 있을 때 70.2%지만, Patch까지 더해지면 15.3%로 떨어진다. 아래 그룹 분석에서도 PI는 Color를 포착한 뒤 Patch를 놓치는 반면, ABD에서는 Color 다음 Patch가 드러난다. 이 비교에서 ABD는 62.3%로 가장 높지만, 편향에 의존하지 않는 이상적 정확도 75.0%에는 못 미친다. 여기의 Group DRO는 편향을 정확히 알려준 oracle 설정과 구분해야 한다.

<div class="figure-row">
<figure>
<img src="/images/accv2024/regroup_PI2.png" alt="PI Baseline" class="fig-pi">
<figcaption class="caption">(a) PI — Color만 발견, Patch 포착 실패.</figcaption>
</figure>
<figure>
<img src="/images/accv2024/regroups_ours.png" alt="Bias Discovery - ABD" class="fig-abd">
<figcaption class="caption">(b) ABD — 학습이 진행되면서 Color → Patch 순으로 발견.</figcaption>
</figure>
</div>

<p class="caption">Colored MNIST에서 각 그룹($G^\odot$, $G^\otimes$) 내 레이블과 편향 특징(Color, Patch) 간의 Pearson 상관계수.</p>

### Real-World Tasks

**편향 annotation이 있는 데이터셋 — CivilComments & MultiNLI**

<p class="caption">
Worst-case test accuracy (%). CivilComments의 <em>Group</em> 열은 각 알고리즘이 그룹화에 사용한 demographic 정보를 나타낸다. MultiNLI의 Group DRO*는 사전 편향 지식으로 직접 정의한 그룹을 사용하는 oracle 설정이다.
</p>

| Algorithm | CivilComments | Group (CC) | MultiNLI |
|:---|:---:|:---:|:---:|
| ERM | 56.0 | *None* | 61.8 |
| IRM | 66.3 | *(label × Black)* | — |
| Group DRO | 69.1 | *(label)* | 62.7 |
| Group DRO | 70.0 | *(label × Black)* | — |
| JTT | 69.3 | *None* | 63.2 |
| PI | 61.1 | *None* | 61.5 |
| **ABD (Ours)** | **71.1** | *None* | **67.1** |
| *Group DRO\* (oracle)* | — | — | *67.5* |

**편향 annotation이 없는 데이터셋 — Camelyon17 & FMoW (WILDS)**

<p class="caption">
Camelyon17-wilds는 OOD average accuracy, FMoW-wilds는 worst-region accuracy (%).
</p>

| Algorithm | Camelyon17 | FMoW |
|:---|:---:|:---:|
| ERM | 70.3 ± 6.4 | 32.3 ± 1.3 |
| IRM | 59.5 ± 7.7 | 31.7 ± 1.2 |
| Group DRO | 68.4 ± 7.3 | 30.8 ± 0.8 |
| CORAL | 59.5 ± 7.7 | 32.8 ± 0.7 |
| JTT | 63.8 ± 1.4 | 33.4 ± 0.9 |
| PI | 71.7 ± 7.5 | 31.2 ± 0.3 |
| CGD | 69.4 ± 7.9 | 32.0 ± 2.3 |
| LISA | 77.1 ± 6.5 | **35.5 ± 0.7** |
| **ABD (Ours)** | **81.1 ± 4.8** | 34.1 ± 2.5 |

CivilComments에서 편향 정보를 쓰지 않은 ABD의 <strong>최저 그룹 정확도는 71.1%</strong>였다. 편향 정보로 그룹을 정한 Group DRO(label × Black)는 70.0%였다. MultiNLI에서 ABD는 67.1%로, 수작업으로 그룹을 정한 Group DRO와 0.4%p 차이였다. Camelyon17에서는 ABD가 LISA보다 높았고(81.1% 대 77.1%), FMoW에서는 LISA가 더 높았다(35.5% 대 34.1%).

![MultiNLI Analysis](/images/accv2024/mnli_analysis3.webp)

<p class="caption">
MultiNLI에서 오분류 그룹 $G^\otimes$의 편향 구성 변화. Negation 편향 발견 후 Overlap 편향이 점차 드러난다.
</p>

### MetaShift — Distributional Distance에 따른 성능 변화

MetaShift에서는 training과 test 간 distributional distance를 조절하여 각 방법의 강건성을 평가한다. ABD는 distance 0.71 이상의 모든 구간에서 가장 높은 정확도를 보이며, 격차는 가장 먼 1.43에서 가장 크다.

<p class="caption">
MetaShift test accuracy (%). Distance가 클수록 분포 차이가 크다.
</p>

| Distance | 0.44 | 0.71 | 1.12 | 1.43 |
|:---|:---:|:---:|:---:|:---:|
| ERM | 80.1 | 68.4 | 52.1 | 33.2 |
| IRM | 79.5 | 67.4 | 51.8 | 32.0 |
| Group DRO | 77.0 | 68.9 | 51.9 | 34.2 |
| LISA | **81.3** | 69.7 | 54.2 | 37.5 |
| **ABD (Ours)** | 80.4 | **71.8** | **55.2** | **41.8** |

Distance가 가장 작은 0.44에서는 LISA(81.3%)가 근소하게 앞서지만, 0.71 이상에서는 모든 구간에서 ABD가 1위이며 가장 먼 1.43에서는 ABD(41.8%)가 LISA(37.5%)를 4.3%p 앞선다. 분포 차이가 큰 실제 OOD 환경에서 ABD가 특히 유리할 수 있음을 시사한다.

<img src="/images/accv2024/gradcam_compressed.webp" alt="GradCAM" style="max-width: 55%;">

<p class="caption">
MetaShift 테스트 데이터의 GradCAM 시각화. ERM은 배경에 의존하지만, ABD는 대상 객체에 집중한다.
</p>

### Label Noise

보충자료의 편향 없는 MNIST 실험에서 학습 레이블에 25% 노이즈를 넣으면, ABD는 58.0%, ERM은 73.0%를 기록한다. 발견 단계에서 레이블 노이즈를 편향으로 취급한 데서 비롯된 결과로 본다. 예측 오류로 그룹을 나누다 보니, 레이블 자체가 틀린 샘플에도 영향을 받는다.

{{< paper-abstract >}}
Training deep neural networks with empirical risk minimization (ERM) often captures dataset biases, hindering generalization to new or unseen data. Previous solutions either require prior knowledge of biases or utilize training intentionally biased models as auxiliaries; however, they still suffer from multiple biases. To address this, we introduce Adaptive Bias Discovery (ABD), a novel learning framework designed to mitigate the impact of multiple unknown biases. ABD trains an auxiliary model to be adapted to biases based on the debiased parameters from the debiasing phase, allowing it to navigate through multiple biases. Then, samples are reweighted based on the discovered biases to update debiased parameters. Extensive evaluations of synthetic experiments and real-world datasets demonstrate that ABD consistently outperforms existing methods, particularly in real-world applications where multiple unknown biases are prevalent.
{{< /paper-abstract >}}
