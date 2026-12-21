---
title: "Concept — Matrix Factorization, SVD & NMF (Sections 8.1–8.4)"
repo: "SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE"
organization: "SuleimanHajizadeh"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, matrix-factorization, svd, nmf, als, k-means]
created: 2026-12-20
updated: 2026-12-20
---

# Matrix Factorization, SVD & NMF (Sections 8.1–8.4)

> Source: [chapter_8_az.md](../../chapter_8_az.md) · Related: [Weighted, Nonlinear & GLRM](weighted-nonlinear-and-glrm-factorization.md) · [AZ ML Terminology](azerbaijani-ml-terminology.md) · [Knowledge Map](../syntheses/knowledge-map.md)

---

## 🇬🇧 English

### 1. Exact vs. Approximate Matrix Factorization (Section 8.1)
In [chapter_8_az.md](../../chapter_8_az.md), matrix factorization generalizes scalar factoring to an $n \times d$ matrix $A = B C$, where $B$ is $n \times k$ and $C$ is $k \times d$.
- **Exact factorization** requires $k \ge \operatorname{rank}(A)$ and typically enforces algebraic structure such as orthogonality or triangular form (LU, QR, exact SVD).
- **Approximate (low-rank) factorization** uses $k \ll \operatorname{rank}(A)$ for compression and optimization. Truncated SVD decomposes $n \times d$ matrix $D$ as:
  $$D \approx Q_k \Sigma_k P_k^T$$
  reducing stored entries from $nd$ to $(n + d + k)k$ (e.g., for $n = d = 10^6, k = 1000$, storage drops from $10^{12}$ to $\approx 2 \times 10^9$, or 0.2%).

### 2. Optimization-Based Factorization & K-Means (Section 8.2)
By formulating factorization as an optimization problem over factor matrices $U \in \mathbb{R}^{n \times k}$ and $V \in \mathbb{R}^{d \times k}$ with custom objective functions and constraints, many ML algorithms emerge as special cases. Specifically, **K-Means clustering** (Section 8.2.1) is a mixed-integer matrix factorization problem:
$$\min_{U, V} \| D - U V^T \|_F^2 \quad \text{subject to } u_{ij} \in \{0, 1\},\ \text{orthogonal columns of } U$$
solved via block coordinate descent.

### 3. Unconstrained Matrix Factorization (Section 8.3)
The unconstrained objective $J = \frac{1}{2}\| D - U V^T \|_F^2$ admits the SVD solution up to non-unique basis transformations (orthogonal or non-orthogonal) as long as $U_0 V_0^T$ is preserved. Section 8.3 covers optimization over both fully observed matrices and sparse recommender matrices (`8.3.2`):
- **Stochastic Gradient Descent (SGD)** (`8.3.2.1`)
- **Coordinate Descent** (`8.3.2.2`)
- **Block Coordinate Descent / Alternating Least Squares (ALS)** (`8.3.2.3`)

### 4. Nonnegative Matrix Factorization — NMF (Section 8.4)
NMF restricts factors to nonnegative entries ($U \ge 0, V \ge 0$), yielding parts-based, interpretable representations (`8.4.3`, `8.4.4`):
- **Frobenius Norm Objective** (`8.4.1`) with box constraints solved via **Projected Gradient Descent** (`8.4.1.1`) or **duality** (`8.4.2`).
- **I-Divergence Objective** (`8.4.5`) for count/nonnegative distributions.

---

## 🇦🇿 Azərbaycan dili

### 1. Dəqiq və Təxmini Matris Faktorizasiyası (Bölmə 8.1)
[chapter_8_az.md](../../chapter_8_az.md) mətninə əsasən, $n \times d$ ölçülü $A$ matrisinin $A = B C$ ($n \times k$ və $k \times d$) hasilinə ayrılması skalyar vuruqlara ayırmanın ümumiləşdirilməsidir:
- **Dəqiq faktorizasiya** üçün $k \ge \operatorname{rank}(A)$ olmalıdır və ortoqonallıq və ya üçbucaqlı forma kimi xətti cəbr xassələri tələb olunur (LU, QR, dəqiq SVD).
- **Təxmini (aproksimativ) faktorizasiya** isə sıxılma və optimallaşdırma məqsədilə $k \ll \operatorname{rank}(A)$ seçir. Kəsilmiş SVD $D \approx Q_k \Sigma_k P_k^T$ şəklində element sayını $nd$-dən $(n+d+k)k$-ya endirir (məs., $n=d=10^6, k=1000$ olduqda element sayı $10^{12}$-dən təxminən $2 \times 10^9$-a, yəni cəmi 0.2%-ə düşür).

### 2. Optimallaşdırma Əsaslı Faktorizasiya və K-Means (Bölmə 8.2)
Məqsəd funksiyası və məhdudiyyətləri dəyişməklə bir çox maşın öyrənməsi metodunu matris faktorizasiyasının xüsusi halı kimi ifadə etmək olar. Bölmə 8.2.1 göstərir ki, **K-Means** klasterləşdirməsi $u_{ij} \in \{0,1\}$ və sütun ortoqonallığı şərtləri altında $\|D - U V^T\|_F^2$ funksiyasını minimuma endirən **qarışıq tamədədli matris faktorizasiyası**dır və blok koordinat enişi ilə həll olunur.

### 3. Məhdudiyyətsiz Matris Faktorizasiyası (Bölmə 8.3)
$J = \frac{1}{2}\| D - U V^T \|_F^2$ məhdudiyyətsiz məsələsi SVD ilə eyni optimal həll dəyərini verir, lakin bazis seçimi unikal deyil. Bölmə 8.3 tam müəyyən edilmiş matrislərdə qradiyent enişi (`8.3.1`) və tövsiyə sistemləri üçün (`8.3.2`) **Stoxastik Qradiyent Enişi** (`8.3.2.1`), **Koordinat Enişi** (`8.3.2.2`) və **Növbələşən Ən Kiçik Kvadratlar — ALS** (`8.3.2.3`) metodlarını izah edir.

### 4. Mənfi Olmayan Matris Faktorizasiyası — NMF (Bölmə 8.4)
NMF faktor matrislərinin mənfi olmamasını tələb edir ki, bu da hissə-əsaslı **interpretasiya oluna bilən** təsvirlər (`8.4.3`, `8.4.4`) yaradır. Frobenius norması (`8.4.1`) qutu məhdudiyyətli **proyeksiya edilmiş qradiyent enişi** (`8.4.1.1`) və **duallıq** (`8.4.2`) vasitəsilə, həmçinin **I-Divergensiya** məqsəd funksiyası (`8.4.5`) ilə həll edilir.
