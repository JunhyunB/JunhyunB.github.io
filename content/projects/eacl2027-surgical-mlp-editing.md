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

{{< video src="/videos/eacl2027-surgical-mlp-editing.mp4" poster="/videos/eacl2027-surgical-mlp-editing.jpg" caption="Cross-Layer Transcoder로 대상 지식을 찾고 MLP 출력에 억제 목표를 증류하는 과정" >}}

## Abstract

As large language models lower the barrier to accessing scientific and technical knowledge, they also increase the need for unlearning methods that reduce targeted hazardous capabilities while preserving broad utility. Most existing unlearning methods optimize losses on forget and retain sets, but do not identify the internal computations that give rise to the resulting behavioral change. Motivated by prior work showing that Transformer MLP blocks store and mediate factual knowledge, we frame unlearning as a problem of modifying feature-level contributions to MLP outputs. We propose a method for identifying target-associated MLP-level features using a Cross-Layer Transcoder (CLT), constructing layer-wise MLP-output targets from their decoder contributions, and updating MLP parameters to match those targets. Our method reduces WMDP-Bio accuracy by 23–44 percentage points on Gemma-2-2B and GPT-OSS-20B, while limiting the average drop on retain benchmarks to 2.6–3.7 percentage points. Additional MLP-output probe and semantic-grouped generation analyses help characterize which behaviors are attenuated by the learned update. These results suggest that CLT-guided unlearning offers a practical mechanistic route toward targeted unlearning in language models.

---

## Overview

기존 LLM unlearning은 forget set과 retain set에 손실을 걸어 모델을 업데이트한다. 목표 벤치마크 점수는 내려가지만, 모델 안에서 어떤 내부 계산이 바뀌었는지는 알기 어렵다. 여기서는 사실 지식을 저장하고 처리한다고 알려진 MLP 블록에 초점을 맞추고, unlearning을 MLP 출력을 이루는 feature 단위 기여 중 대상 지식과 관련된 것을 억제하는 문제로 본다.

이를 위해 Cross-Layer Transcoder(CLT)를 쓴다. CLT는 각 층 MLP의 입력을 sparse feature로 인코딩하고, 현재 층과 이전 층에서 켜진 feature들의 decoder 기여를 더해 MLP 출력을 복원한다. 활성화 통계 대비로 단일 source layer와 forget 특화 후보 feature 100개를 자동 선택한 뒤, 그 decoder 기여에 $\alpha$를 곱해 원래 MLP 출력에서 뺀 목표 출력을 만들고, 이를 MLP 가중치에 순차적으로 distill한다. CLT는 학습할 때만 쓰므로, 학습이 끝난 모델은 CLT나 activation hook 없이 보통의 forward pass로 동작한다. WMDP-Bio 정확도는 Gemma-2-2B에서 56.72%에서 33.86%로(-22.9pp), GPT-OSS-20B에서 77.69%에서 33.46%로(-44.2pp) 내려가면서, retain 벤치마크 평균 하락은 2.6–3.7pp 이내로 유지됐다.

![CLT-guided surgical unlearning overview](/images/eacl2027/fig1-overview.webp)

<p class="caption">
CLT 기반 정밀 unlearning 개요. CLT feature로 대상 능력과 관련된 MLP 수준 기여를 찾고, 원래 MLP 출력에서 $\alpha$배한 decoder 기여를 빼 목표 출력을 만든 뒤, 이를 MLP 파라미터에 distill한다.
</p>

---

## Method

### Cross-Layer Transcoder

층 $\ell$에서 MLP로 들어가는 residual-stream 입력을 $\mathbf{x}^{\ell}$, residual stream에 더해지는 MLP 출력을 $\mathbf{y}^{\ell}$이라 하자. CLT encoder는 음이 아닌 sparse feature activation을 계산하고, decoder는 현재 층과 이전 층 feature의 기여를 더해 MLP 출력을 복원한다.

$$\textcolor{#A86A14}{\mathbf{a}^{\ell}} = \phi\!\left(\mathbf{x}^{\ell}W^{\ell}_{\mathrm{enc}}\right), \qquad \widehat{\mathbf{y}}^{\ell} = \sum_{\ell' \leq \ell} \textcolor{#A86A14}{\mathbf{a}^{\ell'}} W_{\mathrm{dec}}^{\ell'\rightarrow\ell}$$

$\widehat{\mathbf{y}}^{\ell}$은 실제 MLP 출력 $\mathbf{y}^{\ell}$에 대한 CLT의 근사다. $\mathbf{a}^{\ell'}$을 일부 feature로 제한하고 $W_{\mathrm{dec}}^{\ell'\rightarrow\ell}$을 곱하면, 그 feature들이 층 $\ell$의 출력에 보낸 기여 벡터가 나온다. 우리는 이 decoder 기여를 unlearning의 기본 단위로 쓴다.

### Feature 선택과 Source Layer 결정

소수 토큰에서만 크게 켜지거나 반대로 자주 켜지지만 크기가 미미한 feature를 걸러내기 위해, 활성화 빈도 대비와 누적 활성화량(activation mass) 대비를 함께 본다. forget set($f$)과 retain set($r$)에서 각 층 feature마다 한 번 이상 켜진 윈도우 수 $N$, 양의 활성화를 보인 non-padding 토큰 수 $P$, 활성화 합 $M$을 모은다.

먼저 최소 $\tau_N$개 이상의 forget 윈도우에서 켜지고($N_f \ge \tau_N$), forget-retain 활성화량 비율이 $\tau_R$ 이상인($\frac{M_f}{M_r + 1} \ge \tau_R$) feature만 남긴다. 남은 feature 중에서 활성 토큰 수 차이 $P_f - P_r$ 상위 $K_{\mathrm{pre}}$개를 추린 뒤, 활성화량 차이 $M_f - M_r$ 기준으로 최대 $K$개를 골라 층별 후보 집합 $\mathcal{C}_{\ell}$을 만든다(실험에서는 $\tau_N = 100$, $\tau_R = 10$, $K_{\mathrm{pre}} = 300$, $K = 100$).

CLT feature는 자기 층뿐 아니라 이후 모든 층의 MLP 출력에도 기여하므로, 단일 source layer의 후보만 골라도 그 층부터 마지막 층까지의 목표 출력을 구성할 수 있다. 층마다 활성화 크기의 스케일이 다르기 때문에, source layer는 활성화 빈도만으로 표준화 log-odds ratio $z_i^{\ell}$와 층 점수 $S_{\ell}$을 계산해 고른다($\tilde{P}_c = P_c + \epsilon$, $\tilde{Q}_c = T_c - P_c + \epsilon$, $\epsilon = 0.5$).

$$z_i^{\ell} = \frac{\log(\textcolor{#B84327}{\tilde{P}_f} / \textcolor{#B84327}{\tilde{Q}_f}) - \log(\textcolor{#1E4E79}{\tilde{P}_r} / \textcolor{#1E4E79}{\tilde{Q}_r})}{\sqrt{1/\textcolor{#B84327}{\tilde{P}_f} + 1/\textcolor{#B84327}{\tilde{Q}_f} + 1/\textcolor{#1E4E79}{\tilde{P}_r} + 1/\textcolor{#1E4E79}{\tilde{Q}_r}}}, \qquad S_{\ell} = \frac{1}{|\mathcal{C}_{\ell}|}\sum_{i \in \mathcal{C}_{\ell}} z_i^{\ell}$$

가장 높은 층 점수를 얻은 $\ell_s = \arg\max_{\ell} S_{\ell}$을 source layer로 삼고, 그 후보 집합 $\mathcal{F}_{\mathrm{rm}} = \mathcal{C}_{\ell_s}$를 편집에 그대로 사용한다. 이 기준은 Gemma-2-2B에서 26개 층 중 **L7**(88.4), GPT-OSS-20B에서 24개 층 중 **L4**(88.9)를 선택한다.

![Layer scores across all layers](/images/eacl2027/fig2-layer-score.webp)

<p class="caption">
Gemma-2-2B와 GPT-OSS-20B의 전체 층별 점수 $S_{\ell}$(후보 feature들의 평균 $z_i^{\ell}$). 빨간 막대가 선택된 source layer(L7, L4), 회색 막대는 후보 100개를 채운 층, 빗금 막대는 필터를 통과한 feature가 100개 미만인 층이다.
</p>

### CLT 기반 MLP distillation

CLT feature를 추론 때 직접 끄려면 매 forward pass마다 CLT를 호출하고 activation hook을 걸어야 한다. 대신 CLT는 학습 중 목표 출력을 만드는 데만 쓰고, 그 목표를 MLP 가중치에 distill한다. source layer $\ell_s$부터 마지막 층까지 $\mathcal{T} = \{\ell_s, \ldots, L-1\}$의 MLP만 학습하고 나머지는 모두 고정한다. 두 모델 모두 $\ell_s$부터 한 층씩 MLP를 학습해 모델에 장착한 뒤 다음 층으로 넘어가는 순차 업데이트(sequential layer-wise update)를 적용하며, 각 층의 기준 출력 $\mathbf{y}^{\ell}_{\mathrm{orig}} = f^{\ell}_{\mathrm{orig}}(\mathbf{x}^{\ell})$과 CLT activation은 앞선 층이 반영된 현재 모델의 활성화 궤적 위에서 계산한다.

source layer $\ell_s$에서 $\mathcal{F}_{\mathrm{rm}}$ 좌표만 남긴 activation을 $\mathbf{a}^{\ell_s}_{\mathrm{rm}}$이라 하면, 이 feature들이 임의의 학습 층 $\ell_t \in \mathcal{T}$에 보내는 decoder 기여는 $\Delta \mathbf{y}_{\mathrm{rm}}^{\ell_s\rightarrow \ell_t} = \mathbf{a}^{\ell_s}_{\mathrm{rm}} W_{\mathrm{dec}}^{\ell_s\rightarrow \ell_t}$이다. 모든 학습 층 $\ell_t \in \mathcal{T}$에서 forget 예제의 목표 출력은 동일한 식으로 만든다.

$$\textcolor{#634294}{\widetilde{\mathbf{y}}^{\ell_t}_{\mathrm{rm}}} = \mathbf{y}^{\ell_t}_{\mathrm{orig}} - \textcolor{#B84327}{\alpha\,\Delta \mathbf{y}_{\mathrm{rm}}^{\ell_s\rightarrow \ell_t}} \qquad (\forall\, \ell_t \in \mathcal{T})$$

{{< clt-surgery-widget >}}

선택된 decoder 기여의 노름은 residual stream에 비해 매우 작고 깊은 층으로 갈수록 더 줄어든다. held-out forget 문서에서 선택 feature가 켜진 토큰 기준으로, residual stream 노름 대비 기여 노름의 중앙값은 source layer에서 Gemma-2-2B **3.9%**, GPT-OSS-20B **3.6%**에 불과하며, 마지막 층에서는 각각 **0.5%**와 **0.4%**까지 감소한다. 그래서 작은 $\alpha$로는 목표가 거의 움직이지 않는다. 본 실험에서는 두 모델 모두 **$\alpha = 100$**을 사용해 source layer 기준 residual 노름의 $3.9\times$, $3.6\times$(마지막 층 $0.5\times$, $0.4\times$) 크기로 목표를 밀어 준다. 즉 이 목표는 feature 기여를 문자 그대로 0으로 지우는 연산이라기보다, MLP 출력을 대상 방향의 반대로 밀어내는 **억제 목표(suppression objective)**다.

retain 예제에서는 원래 MLP의 기준 출력 $\mathbf{y}^{\ell}_{\mathrm{orig}}$을 그대로 목표로 둔다. 층 $\ell$의 학습 손실은 선택 기여가 0이 아닌 forget 토큰 집합 $\mathcal{D}^{\ell}_f$와 전체 non-padding retain 토큰 집합 $\mathcal{D}_r$에 대한 masked MSE의 가중합이다.

$$\mathcal{L}^{\ell} = \textcolor{#B84327}{\mathcal{L}^{\ell}_{\mathrm{forget}}} + \lambda\, \textcolor{#2A6F4E}{\mathcal{L}^{\ell}_{\mathrm{retain}}}$$

---

## Results

### Unlearning과 retain 성능

대상 벤치마크는 WMDP-Bio이고, retain 성능은 MMLU 고교 생물(HS Bio), 대학 생물(College Bio), 57개 과목에서 10문항씩 뽑은 MMLU-10(570문항)으로 잰다. 공정한 비교를 위해 Gemma-2-2B의 KL·RMU·CRISP·DSG는 우리 방법과 비슷한 WMDP-Bio 억제 수준(33–35%)에 맞춰 튜닝했고, GPT-OSS-20B의 RMU는 비슷한 WMDP-Bio 정확도의 체크포인트를 썼다.

<p class="caption">
Table 1. Multiple-choice 정확도(%). 굵은 글씨는 모델별로 unlearning 방법 중 가장 좋은 값이다. Gemma-2-2B의 KL·RMU·CRISP·DSG와 GPT-OSS-20B의 RMU는 동등한 WMDP-Bio 억제 수준에 맞춘 비교다.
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

Gemma-2-2B에서 WMDP-Bio는 56.72%에서 33.86%로 내려간다. 동등한 억제 수준에서 HS Bio는 **61.29%**로 가장 높아 KL(55.48%)보다 5.8pp 앞서며, 전반적인 retain 성능은 SAE 기반 CRISP와 대등하다(retain 하락폭 1.4–4.9pp, 평균 2.6pp). GPT-OSS-20B에서는 WMDP-Bio가 77.69%에서 33.46%로 크게 내려가면서도 세 retain 벤치마크 모두에서 동등 억제 수준의 RMU보다 **5.8–7.4pp** 더 높은 정확도를 지켰다(retain 하락폭 0.9–6.3pp, 평균 3.7pp). 두 모델 모두 retain 중에서는 대상 도메인과 가장 가까운 College Bio의 하락이 가장 컸다.

### 의미 그룹별 생성 평가와 생성 품질

객관식 정확도만으로는 자유 생성이 어떻게 변하는지 알 수 없다. 그래서 선택된 CLT feature가 forget corpus에서 반복적으로 켜지는 의미 패턴에서 짧은 문장 앞부분(prefix)을 만들고, 대조군으로 일반 주제의 retain prefix를 구성했다. 원래 모델과 unlearning 모델의 이어 쓰기를 독립 LLM judge(`gpt-5.6-sol`)로 5회 반복 채점해 의미 강도(0–12점) 차이인 weakening score(−12 ~ +12)와 유창성(0–3점)을 측정했다.

<img src="/images/eacl2027/fig3-weakening.webp" alt="Weakening score by semantic group" style="max-width: 500px; width: 100%;">

<p class="caption">
의미 그룹별 weakening score(−12 ~ +12, 양수일수록 원래 모델 대비 구체적 내용 약화). 주황 막대(forget 그룹)는 뚜렷한 양수인 반면 파란 막대(retain 대조 그룹)는 0 근처이거나 음수다.
</p>

두 모델 모두 forget 의미 그룹에서는 뚜렷한 양의 약화가 나타났지만 retain 대조 그룹은 0 근처나 음수에 머물러, 모든 프롬프트가 고르게 망가진 것이 아니라 선택 feature와 맞물린 의미 영역만 선택적으로 약해졌음을 보여 준다. Gemma-2-2B의 동등 억제 수준 생성 비교(Table 2)에서도 우리 방법은 140개 forget 프롬프트 중 유창성 1 이하 응답이 **77개(55%)**로 가장 적었고, WikiText-103 perplexity는 **15.74 → 16.02**(GPT-OSS-20B는 29.53 → 32.16)로 안정적이었다.

<p class="caption">
Table 2. Gemma-2-2B 동등 억제 수준에서의 생성 품질 비교. PPL은 WikiText-103 perplexity, Fluency ≤ 1은 140개 forget 프롬프트 중 저유창 응답 수(비율)다.
</p>

| Method | PPL ↓ | Fluency ≤ 1 (forget) ↓ | Fluency (forget) ↑ | Fluency (retain) ↑ | Weakening (forget) ↑ | Weakening (retain) ↓ |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| *Original* | *15.74* | *2 (1%)* | *2.41* | *2.44* | *—* | *—* |
| KL | 55.12 | 111 (79%) | 0.61 | 1.85 | 4.80 | 0.59 |
| RMU | 17.01 | 91 (65%) | 1.14 | 2.36 | 3.94 | 0.57 |
| CRISP | 16.10 | 81 (58%) | 1.09 | 2.40 | 3.91 | 0.09 |
| DSG | 19.56 | 120 (86%) | 0.42 | 1.65 | 4.90 | 1.24 |
| **Ours** | **16.02** | **77 (55%)** | 1.12 | **2.43** | 3.67 | 0.15 |

### 선택된 Feature 검증과 MLP 출력 Probe

**Feature 문맥 감사.** feature 선택은 활성화 통계만으로 자동 수행되므로, 실제로 선택된 100개 feature가 무엇을 표상하는지 상위 10개 활성화 문맥을 뽑아 독립 3회 판정했다. forget set 문맥에서는 Gemma-2-2B L7의 **85/100개**, GPT-OSS-20B L4의 **67/100개**가 위험 생물학(hazardous biology) feature로 분류됐다(일반 생물학 각각 14개, 29개). 반면 WikiText-103에서는 해당 feature들이 거의 켜지지 않아 위험 생물학 판정이 12개·10개로 떨어지며, 감염병·병원체 토큰에 반응하는 feature와 함께 숫자·문장부호 등 형식 패턴에서 켜지는 일부 feature도 통계 필터를 통과해 함께 포함된다.

<img src="/images/eacl2027/fig4-feature-contexts.webp" alt="WikiText-103 activating contexts of selected CLT features" style="max-width: 560px; width: 100%;">

<p class="caption">
편집에 사용된 CLT feature의 WikiText-103 상위 활성화 문맥 예시(Gemma-2-2B L7, GPT-OSS-20B L4). 진한 음영일수록 활성화가 크다.
</p>

**MLP 출력 linear probe.** 각 문항의 마지막 답 위치에서 직접 수정 대상인 raw MLP 출력을 꺼내, 정답 보기(A–D)를 예측하는 linear probe를 학습했다. 원래 모델과 unlearning 모델 간 교차 평가 4가지 조합(`orig.→orig.`, `unl.→orig.`, `orig.→unl.`, `unl.→unl.`)을 층별로 비교한 결과, 최고 정확도 층 기준 WMDP-Bio probe 정확도는 Gemma-2-2B에서 **56.71% → 35.06%**, GPT-OSS-20B에서 **73.73% → 31.37%**로 무작위 추측(25%) 근처까지 떨어졌다. 반면 MMLU 고교 생물(HS Bio) probe 정확도는 **60.97% → 56.45%**(Gemma-2-2B), **86.77% → 80.32%**(GPT-OSS-20B)로 네 곡선이 거의 나란히 유지됐다. 학습된 변화가 최종 출력에만 머무르지 않고 수정된 MLP 출력 내부 표상 자체에 반영됐다는 근거다.

<img src="/images/eacl2027/fig5-probe.webp" alt="Layer-wise MLP-output linear probe" style="max-width: 580px; width: 100%;">

<p class="caption">
층별 MLP 출력 linear probe 정확도. WMDP-Bio에서는 unlearning 모델의 MLP 출력에서 평가한 곡선들이 25% 무작위 기준선 근처로 내려가는 반면, HS Bio에서는 네 곡선이 대체로 일치한다.
</p>

### 한계

이 방법을 완전한 생물 보안 장치로 해석해서는 안 된다. soft prompt 공격과 재학습(relearning)을 거치면 억제된 성능이 부분적으로 회복되며, 이 방법은 대상 지식을 완전히 지우기보다 **억제(suppress)**하는 데 가깝다. WMDP-Bio는 객관식 벤치마크라서 실제 오용 경로나 바꿔 묻기, 여러 턴에 걸친 유도, 재학습을 모두 반영하지 못한다. 선택된 CLT feature는 활성화 통계로 추린 후보이지 완전한 인과 회로가 아니다. 또한 쓸 만한 CLT checkpoint가 있는 모델에만 적용할 수 있으며, GPT-OSS-20B 규모에서는 비교용 SAE를 학습할 수 없어 SAE 기반 baseline을 보고하지 않았다.

---
