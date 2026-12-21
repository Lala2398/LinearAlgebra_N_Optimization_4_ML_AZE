---
title: "Concept — Weighted, Nonlinear & Generalized Low-Rank Models (Sections 8.5–8.9)"
repo: "SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE"
organization: "SuleimanHajizadeh"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, weighted-mf, logistic-mf, glrm, factorization-machines, glove]
created: 2026-12-20
updated: 2026-12-20
---

# Weighted, Nonlinear & Generalized Low-Rank Models (Sections 8.5–8.9)

> Source: [chapter_8_az.md](../../chapter_8_az.md) · Related: [Matrix Factorization & SVD](matrix-factorization-and-svd.md) · [AZ ML Terminology](azerbaijani-ml-terminology.md) · [Knowledge Map](../syntheses/knowledge-map.md)

---

## 🇬🇧 English

Sections 8.5 through 8.9 of [chapter_8_az.md](../../chapter_8_az.md) extend standard Frobenius-norm matrix factorization to weighted, probabilistic, nonlinear, heterogeneous, and multi-matrix settings:

1. **Weighted Matrix Factorization (Section 8.5)**:
   - Assigns explicit weights to matrix entries, crucial for nonnegative sparse matrices (`8.5.1`) and **negative sampling** in SGD (`8.5.2.1`).
   - Covers three major applications: **implicit-feedback recommender systems** (`8.5.3`), **link prediction in adjacency matrices** (`8.5.4`), and **word–word context embeddings with GloVe** (`8.5.5`).
2. **Nonlinear Matrix Factorizations (Section 8.6)**:
   - **Logistic Matrix Factorization** (`8.6.1`): Applies $\text{Sigmoid}(x) = 1 / (1 + \exp(-x))$ to $U V^T$ so observed frequencies $D \sim P = \operatorname{Sigmoid}(U V^T)$ maximize log-likelihood via gradient descent (`8.6.1.1`).
   - **Maximum Margin Matrix Factorization (MMMF)** (`8.6.2`): Margin-based formulation analogous to SVM objectives.
3. **Generalized Low-Rank Models — GLRM (Section 8.7)**:
   - Extends low-rank approximation beyond real-valued entries to handle **categorical entries** (`8.7.1`) and **ordinal entries** (`8.7.2`) with tailored loss functions.
4. **Shared Matrix Factorization (Section 8.8)**:
   - Jointly factorizes multiple related matrices with shared latent factor matrices, updating via gradient descent (`8.8.1`) across arbitrary multi-view/multi-relational scenarios (`8.8.2`).
5. **Factorization Machines (Section 8.9)**:
   - Generalizes matrix factorization to arbitrary feature vectors by modeling pairwise feature interactions via low-rank inner products.

---

## 🇦🇿 Azərbaycan dili

[chapter_8_az.md](../../chapter_8_az.md) mətninin 8.5–8.9-cu bölmələri klassik Frobenius normalı matris faktorizasiyasını çəkili, ehtimal, qeyri-xətti, heterogen və paylaşılan ssenarilərə genişləndirir:

1. **Çəkili Matris Faktorizasiyası (Bölmə 8.5)**:
   - Matris elementlərinə çəkilər təyin edir; mənfi olmayan seyrək matrislər (`8.5.1`) və SGD-də **mənfi seçmə (negative sampling)** (`8.5.2.1`) üçün əsas mexanizmdir.
   - Üç əsas tətbiq sahəsi: **qeyri-aşkar rəy verilənləri ilə tövsiyələr** (`8.5.3`), **qonşuluq matrislərində linklərin proqnozlaşdırılması** (`8.5.4`) və **GloVe ilə söz-söz kontekst yerləşdirməsi** (`8.5.5`).
2. **Qeyri-Xətti Matris Faktorizasiyaları (Bölmə 8.6)**:
   - **Loqistik Matris Faktorizasiyası** (`8.6.1`): İkili/tezlik matrisləri üçün $\text{Sigmoid}(x) = 1 / (1 + \exp(-x))$ funksiyasını tətbiq edərək loqarifmik doğruluğu qradiyent enişi ilə (`8.6.1.1`) maksimallaşdırır.
   - **Maksimum Haşiyəli Matris Faktorizasiyası (MMMF)** (`8.6.2`).
3. **Ümumiləşdirilmiş Aşağı Ranqlı Modellər — GLRM (Bölmə 8.7)**:
   - **Kateqorik elementlərin** (`8.7.1`) və **sıra (ordinal) elementlərin** (`8.7.2`) emalı üçün itki funksiyalarını ümumiləşdirir.
4. **Paylaşılan Matris Faktorizasiyası (Bölmə 8.8)**:
   - Ortaq gizli faktor matrisləri vasitəsilə birdən çox əlaqəli matrisin birgə faktorizasiyasını (`8.8.1`, `8.8.2`) həyata keçirir.
5. **Faktorizasiya Maşınları (Bölmə 8.9)**:
   - İxtiyari əlamət vektorlarında cüt-cüt qarşılıqlı təsirləri aşağı ranqlı skalyar hasillərlə modelləşdirir.
