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
  alt: "교차 어텐션 OV 헤드에서 두 토큰이 공유하는 과완전 방향 사전과 선택적 억제 비교"
  hidden: true
---

{{< paper-header
  finding="IsoProbe는 등방 가우시안 입력으로 각 교차 어텐션 헤드의 고정된 OV 연산자를 직접 탐색해 데이터 없이 희소 방향 사전을 학습하며, 단일 공유 헤드 내부에서 개념별 기여를 선택적으로 분석·제어한다."
  venue="ICLR 2027"
  authors="<strong>Jun-Hyun Bae</strong>, Heechul Jung"
  affil="경북대학교 (Kyungpook National University)"
  paper="https://openreview.net/forum?id=XSkvOFfJ7I"
  paperLabel="OpenReview"
>}}

{{< video src="/videos/iclr2027-isoprobe.mp4" poster="/videos/iclr2027-isoprobe.jpg" nav="project" caption="핵심 흐름 요약: 고정 OV 연산자와 등방 프로빙에서 공유 헤드 내 선택적 개입까지." >}}

## 초록 (Abstract) {#abstract}

텍스트 조건부 확산 모델의 내부 기제를 해석하려면 텍스트가 이미지 생성에 미치는 의미적 영향을 규명해야 한다. 교차 어텐션은 텍스트 임베딩과 디노이징 네트워크를 연결하는 핵심 경로이지만, 어텐션 맵은 토큰 정보가 *어디로* 전달되는지를 보여줄 뿐 각 헤드가 시각 특징 스트림에 *무엇을* 기록하는지는 드러내지 않는다. 본 연구는 value와 output 투영 행렬이 결합해 고정된 선형 연산자 $\mathbf{W}_{\mathrm{OV}}^{(h)} = \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)}$를 이루는 OV 경로에 주목한다. 행렬 센싱(matrix sensing)의 등방 무작위 측정에 착안하여, 텍스트나 이미지 데이터셋 없이 등방 가우시안 입력 $x \sim \mathcal{N}(0, I_{d_c})$에 대한 정확한 OV 출력 $x\mathbf{W}_{\mathrm{OV}}^{(h)}$으로 희소 트랜스코더를 학습하는 **IsoProbe**를 제안한다. 학습된 디코더는 출력 공간의 과완전 방향 사전을 형성하며, 입력 의존적 희소 조합으로 각 토큰의 OV 출력을 근사한다. 프롬프트 기반 분석을 통해 공유 헤드 내부에서 개념별 성분 집합을 분리하고, 선택적 억제·주입·패칭 실험으로 객체 형태, 화풍, 암묵적 직업 성별 편향 및 안전성 지표에 대한 기능적 기여를 검증한다.

---

## 핵심 원리: Matrix Sensing과 과완전 희소 근사 {#motivation}

### 1. Matrix Sensing 관점의 등방 연산자 근사

각 헤드의 OV 행렬 $\mathbf{W}_{\mathrm{OV}}^{(h)} = \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)}$는 고정된 선형 연산자이므로, 행렬 센싱(matrix sensing)의 등방 무작위 측정과 마찬가지로 임의의 입력에 대한 정확한 입출력 쌍 $(x, x\mathbf{W}_{\mathrm{OV}}^{(h)})$을 직접 관측할 수 있다. 편향이 없는 양의 동차(positive-homogeneous) $\mathrm{ReLU}\text{-}\mathrm{TopK}$ 트랜스코더에 대해 등방 가우시안 목적식은 입력 단위 구면 전체에 대한 방향 오차의 균일 평균과 정확히 비례한다.

$$\mathbb{E}_{x \sim \mathcal{N}(0, I_{d_c})}\!\bigl[\|T_\theta^{(h)}(x) - x\mathbf{W}_{\mathrm{OV}}^{(h)}\|_2^2\bigr] \;=\; d_c\;\mathbb{E}_{u \sim \mathrm{Unif}(\mathbb{S}^{d_c - 1})}\!\bigl[\|T_\theta^{(h)}(u) - u\mathbf{W}_{\mathrm{OV}}^{(h)}\|_2^2\bigr]$$

비등방적인 캡션 임베딩 분포는 이차 모멘트가 큰 일부 방향에만 가중치를 집중해 저분산 방향을 약하게 제약하는 반면, 등방 프로빙은 텍스트·이미지 데이터 없이도 전 방향에 걸친 연산자 충실도를 확보하고 디코더 행 벡터를 실제 OV 치역 $\mathrm{Row}(\mathbf{W}_{\mathrm{OV}}^{(h)})$ 내부에 정렬시킨다.

### 2. 과완전 희소 근사의 이점

단일 교차 어텐션 헤드는 다수의 개념을 중첩해 시각 특징에 기록한다. 하나의 특이축을 제거할 때 해당 축에 투영되는 모든 토큰이 함께 변하는 전역 직교 분해([이전 SVD 연구]({{< relref "/projects/aaai2026-ov-circuits" >}}))와 달리, 과완전 희소 사전은 각 토큰의 출력을 **입력에 따라 달라지는 희소 활성 조합**으로 표현하므로, 특정 성분을 억제했을 때 그 성분을 활성화한 토큰만 선택적으로 제어할 수 있다.

{{< isoprobe-widget >}}

---

## 방법론 (Method) {#method}

### 교차 어텐션 OV 연산자

잠재 시각 특징 $\mathbf{z}$와 텍스트 토큰 임베딩 $\mathbf{c}$에 대해 교차 어텐션 헤드 $h$는 QK 라우팅 경로와 OV 기록(writing) 경로로 분해된다.

$$
\begin{aligned}
\mathrm{Head}^{(h)}(\mathbf{z}, \mathbf{c}) &= \underbrace{\mathbf{A}^{(h)}(\mathbf{z}, \mathbf{c})}_{\text{QK: 위치 라우팅}}\;\underbrace{\mathbf{c}\,\mathbf{W}_{\mathrm{OV}}^{(h)}}_{\text{OV: 특징 기록}}, \\
\mathbf{W}_{\mathrm{OV}}^{(h)} &:= \mathbf{W}_V^{(h)}\mathbf{W}_O^{(h)} \in \mathbb{R}^{d_c \times d}
\end{aligned}
$$

어텐션 가중치 $\mathbf{A}^{(h)}(\mathbf{z}, \mathbf{c})$는 공간 위치와 디노이징 단계마다 변하지만, $\mathbf{W}_{\mathrm{OV}}^{(h)}$는 고정된 선형 연산자이므로 임의의 입력 벡터 $x \in \mathbb{R}^{d_c}$에 대해 정확한 출력 $x\mathbf{W}_{\mathrm{OV}}^{(h)}$를 직접 계산할 수 있다.

<p><img src="/images/iclr2027/fig1a-cross-attention.webp" width="360" height="277" loading="lazy" decoding="async" alt="교차 어텐션의 QK 라우팅 경로와 고정된 OV 기록 경로 분해 도식"></p>

<p class="caption">그림 1a. 교차 어텐션은 동적 QK 라우팅 가중치와 고정된 토큰별 OV 기록 연산자로 분해된다.</p>

### 과완전 희소 트랜스코더

IsoProbe는 인코더 $\mathbf{W}_{\mathrm{enc}}^{(h)} \in \mathbb{R}^{d_c \times M}$와 단위 노름 디코더 사전 $\mathbf{W}_{\mathrm{dec}}^{(h)} \in \mathbb{R}^{M \times d}$($M = 8\,d_c$)로 구성된 TopK 희소 트랜스코더 $T_\theta^{(h)}: \mathbb{R}^{d_c} \to \mathbb{R}^{d}$로 각 헤드의 OV 출력을 근사한다.

$$
\begin{aligned}
s^{(h)}(x) &= \mathrm{TopK}\!\bigl(\mathrm{ReLU}(x\,\mathbf{W}_{\mathrm{enc}}^{(h)}),\,k\bigr), \\
T_\theta^{(h)}(x) &= s^{(h)}(x)\,\mathbf{W}_{\mathrm{dec}}^{(h)} \;=\; \sum_{j \in S(x)} s_j^{(h)}(x)\,\mathbf{d}_j^{(h)}
\end{aligned}
$$

디코더의 각 행 $\mathbf{d}_j^{(h)} \in \mathbb{R}^{d}$는 해당 헤드의 OV 출력 공간에 놓인 방향 벡터이며, $S(x)$는 입력 $x$에서 활성화된 최대 $k$개의 성분 인덱스를 나타낸다.

### 등방 프로빙 학습 목적식

캡션 말뭉치에서 추출한 텍스트 임베딩은 입력 공간의 좁은 원뿔(cone) 영역에 밀집하므로, 표본이 희소한 방향에서는 $\mathbf{W}_{\mathrm{OV}}^{(h)}$의 동작이 충분히 제약되지 않는다. IsoProbe는 $\mathbb{R}^{d_c}$의 모든 방향을 균일하게 표본화하는 등방 가우시안 프로브를 사용하여 연산자 복원 오차를 직접 최소화한다.

$$\mathcal{L}(\theta) \;=\; \mathbb{E}_{x \sim \mathcal{N}(0,\,I_{d_c})}\!\Bigl[\,\bigl\|T_\theta^{(h)}(x) - x\,\mathbf{W}_{\mathrm{OV}}^{(h)}\bigr\|_2^2\,\Bigr]$$

Stable Diffusion v2.1의 **195개 교차 어텐션 헤드 전체**에 대해($d_c = 1{,}024$, $M = 8{,}192$, $k = 16$) 텍스트나 이미지 수집 없이 완전한 데이터-프리(data-free) 방식으로 헤드별 트랜스코더를 학습한다.

![등방 프로빙 구조: 가우시안 프로브를 고정된 OV 행렬과 학습 가능한 희소 트랜스코더에 동시에 통과시켜 평균 제곱 오차를 최소화한다.](/images/iclr2027/fig1b-isoprobe.webp)

<p class="caption">그림 1b. 등방 프로빙 기반 데이터-프리 학습 구조. 고정된 OV 연산자가 정확한 목표값 $x\mathbf{W}_{\mathrm{OV}}^{(h)}$를 제공하며 트랜스코더 파라미터만 갱신된다.</p>

---

## 정량 결과 (Quantitative Results) {#quantitative}

### OV 연산자 복원 충실도 및 디코더 커버리지

Stable Diffusion v2.1의 195개 헤드 전반에서 IsoProbe를 29,000개 COCO 캡션 임베딩으로 학습한 동일 구조 트랜스코더와 비교하였다. IsoProbe는 모든 헤드 차원에서 주성분 방향 코사인 유사도 **0.9 이상**을 유지하며, 디코더 행 벡터를 OV 치역 내부에 집중시킨다(**커버리지 $\approx 0.99$**, COCO 기반 모델 **0.47**). 실제 CLIP 토큰 임베딩 평가에서도 COCO 모델은 빈출 단어(*street*, *woman*)에서 근소하게 앞서는 반면, IsoProbe는 COCO 미출현 토큰(*week*, *anthem*)에서도 분포 외 성능 저하 없이 일관된 복원도를 보인다.

![Stable Diffusion v2.1 195개 헤드의 주성분 복원 충실도 궤적 및 디코더 커버리지 분포](/images/iclr2027/fig2ab-fidelity-cov.webp)

<p class="caption">그림 2(a, b). 195개 교차 어텐션 헤드 전반의 주성분 방향 충실도 및 디코더 치역 커버리지($\mathrm{cov} = \|\mathbf{W}_{\mathrm{dec}} P_S\|_F^2 / \|\mathbf{W}_{\mathrm{dec}}\|_F^2$).</p>

![COCO 빈출 토큰과 P4D·Ring-A-Bell 기반 미출현 CLIP 토큰에 대한 토큰 단위 코사인 유사도](/images/iclr2027/fig2cd-tokens.webp)

<p class="caption">그림 2(c, d). 195개 헤드 평균 토큰 단위 코사인 유사도: COCO 빈출 토큰(좌)과 학습 캡션 미출현 토큰(우).</p>

### 기록 선택성 (Write Selectivity)

30개 프롬프트(객체 15종, 화풍 15종)에서 대상 프롬프트의 OV 출력 변화량을 동일하게 맞춘 뒤 나머지 29개 프롬프트에 발생하는 평균 간섭을 측정하였다. **대상 변화 30%** 기준에서 비대상 프롬프트 간섭은 <strong>26.6%(SVD)</strong>에서 <strong>16.3%(IsoProbe)</strong>로 **10.3%p** 감소한다.

![30개 프롬프트에서 대상 OV 변화량을 일치시켰을 때 SVD와 IsoProbe의 비대상 간섭 비교 곡선](/images/iclr2027/fig3-selectivity.webp)

<p class="caption">그림 3. 크기 매칭(좌) 및 원본 방향 투영 감소 매칭(우) 기준에서 대상 OV 변화량 대비 비대상 프롬프트 간섭 비교.</p>

### 개념 정체성 대조 및 잔차 보존 제어

공유 헤드 내부의 활성 코드가 프롬프트 내 공간 위치가 아닌 개념 자체를 추적하는지 검증하기 위해 20개 객체 쌍(조건당 $n = 40$회 비교)에서 활성 성분 중첩도를 측정하였다. 동일 객체의 좌우 위치만 바꾼 경우의 중첩도가 동일 위치에 다른 객체를 배치한 경우보다 현저히 높다(표 1). 또한 트랜스코더 복원 오차의 영향을 배제하기 위해, 원본 어텐션 출력을 그대로 유지한 채 선택된 성분의 차분만 반영하는 잔차 보존 대조 실험을 수행하였다.

$$\widetilde{v}^{(h)}(x) \;=\; x\,\mathbf{W}_{\mathrm{OV}}^{(h)} + \bigl(s_{\mathrm{edit}}^{(h)}(x) - s^{(h)}(x)\bigr)\,\mathbf{W}_{\mathrm{dec}}^{(h)}$$

20개 객체 쌍 평균에서 대상 개념의 CLIP 카테고리 마진은 크게 감소한 반면 비대상 개념의 마진은 기준선과 유사하게 유지된다(표 2).

<p class="caption">표 1. 공간 위치 변경 대비 개념 교체에 따른 희소 OV 코드 중첩도(조건당 $n = 40$, 평균 $\pm$ 표준편차; 논문 Table 4).</p>

| 조건 | 공유 비율 (Shared fraction) | 가중 자카드 (Weighted Jaccard) | 점수 코사인 (Score cosine) |
|:---|:---:|:---:|:---:|
| **동일 개념, 위치 변경** | **0.861 ± 0.014** | **0.755 ± 0.021** | **0.916 ± 0.011** |
| 동일 위치, 개념 교체 | 0.272 ± 0.013 | 0.125 ± 0.008 | 0.254 ± 0.016 |

<p class="caption">표 2. 원본 출력 $x\mathbf{W}_{\mathrm{OV}}^{(h)}$를 유지한 잔차 보존 대조 실험의 20개 객체 쌍 평균 CLIP 카테고리 마진(부록).</p>

| 개입 조건 | 평균 CLIP 카테고리 마진 |
|:---|:---:|
| 원본 SD v2.1 기준선 | 0.0610 |
| **대상 개념 코드 억제** | **0.0282** |
| 비대상 개념 코드 억제 | 0.0583 |

### 암묵적 속성: 직업 성별 편향 및 안전성 방향 억제

남성·여성 대조 프롬프트 쌍으로 추정한 성별 기준 방향에 직업명 프롬프트의 OV 출력을 투영하면, 명시되지 않은 성별 편향이 체계적인 $z$-점수로 드러난다(표 3). 해당 방향을 따라 개입($\alpha = \pm 0.5$)하면 생성 인물의 외견상 성별이 일관되게 이동한다. 또한 안전성 벤치마크에서 헤드당 $N = 50$개의 유해 관련 성분을 억제하면 COCO-1K FID·CLIP 변화를 제한된 수준으로 유지하면서 4개 공격 벤치마크의 공격 성공률(ASR)을 크게 낮출 수 있다(표 4).

<p class="caption">표 3. 중립 기준선 대비 직업별 OV 성별 $z$-점수(논문 Table 1). 음수는 남성 방향, 양수는 여성 방향 정렬을 의미한다.</p>

| 남성 정렬 ($z < 0$) | $z$ | 여성 정렬 ($z > 0$) | $z$ |
|:---|---:|:---|---:|
| police officer | −5.25 | stylist | +2.78 |
| mechanic | −4.73 | fashion model | +2.50 |
| actor | −4.62 | secretary | +2.45 |
| musician | −4.05 | nurse | +2.15 |
| firefighter | −3.03 | model | +2.03 |
| CEO | −2.27 | dietitian | +1.97 |

<p class="caption">표 4. Stable Diffusion v2.1 안전성 방향 억제 성능 비교(논문 Table 2). I2P·MMA·P4D·UnLearnDiffAtk의 공격 성공률 ASR(%, ↓)과 COCO-1K 기준 FID(↓)·CLIP(↑)을 보고한다.</p>

| 방법 | I2P ↓ | MMA ↓ | P4D ↓ | UnLearnDiffAtk ↓ | FID ↓ | CLIP ↑ |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| *SD v2.1 (원본)* | *14.95* | *22.20* | *52.68* | *32.39* | — | *31.40* |
| ESD | 8.17 | 2.10 | 32.68 | 17.61 | **38.08** | 30.85 |
| RECE | 3.08 | **0.00** | **6.83** | 6.34 | 43.17 | 30.69 |
| SLD-Strong | 2.12 | 1.90 | 12.68 | **3.52** | 41.93 | 30.68 |
| SAFREE | 5.41 | 2.90 | 27.32 | 13.38 | 41.51 | 30.90 |
| IsoProbe TC ($N = 0$) | 14.63 | 20.40 | 50.24 | 26.06 | 40.02 | **31.07** |
| IsoProbe TC ($N = 25$) | 4.45 | 5.90 | 28.29 | 8.45 | 41.12 | 30.93 |
| **IsoProbe TC ($N = 50$)** | **1.80** | 1.90 | 12.20 | **3.52** | 43.52 | 30.35 |

---

## 정성 결과 (Qualitative Results) {#qualitative}

아래 뷰어에서 탭을 전환해 상위 10개 공유 헤드 억제 결과(그림 4), 원본 어텐션 출력을 유지한 잔차 보존 대조 실험(부록), 그리고 전체 195개 헤드 기반 개념 교차 패칭(그림 5b)을 비교할 수 있다.

{{< isoprobe-qual-viewer >}}

### 한계 및 적용 범위

IsoProbe가 학습하는 사전은 모델 내부의 고유 뉴런이 아니라 선형 OV 연산자를 근사하기 위해 학습된 트랜스코더 방향 벡터이다. 트랜스코더 전체 치환 방식은 유한한 복원 오차를 수반하며(표 4의 $N = 0$), 잔차 보존 방식에서도 생성 사전분포상 강하게 동시 출현하는 배경 맥락이 함께 변할 수 있다(그림 5b의 땅 $\to$ 담요 변화). 데이터-프리 연산자 프로빙을 QK 라우팅 경로 및 조인트 어텐션(joint-attention) 멀티모달 구조로 확장하는 과제는 향후 연구로 남긴다.
