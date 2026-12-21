---
title: "AGENTS — LLM Wiki Schema & Skip-Worktree Protocol"
repo: "SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE"
organization: "SuleimanHajizadeh"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, skip-worktree, linear-algebra, optimization, ml]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — LLM Wiki Schema & Operations Guide

> Navigation: [Wiki Index](wiki/index.md) · [Overview](wiki/overview.md) · [Raw Sources Catalog](wiki/raw/README.md) · [Wiki Log](wiki/log.md) · [CLAUDE.md](CLAUDE.md)

---

## 🇬🇧 English

### 1. Repository Purpose & Three-Layer Architecture (Karpathy LLM Wiki)
`LinearAlgebra_N_Optimization_4_ML_AZE` is a collaborative Azerbaijani translation and study archive of Charu C. Aggarwal's *Linear Algebra and Optimization for Machine Learning* (Springer Nature Switzerland AG, 2020), including translated Markdown/Typst/DOCX/PDF drafts of Chapter 8 (*Matrix Factorization*), Chapter 7 & 8 PDFs, vector/raster diagrams, Obsidian configuration, and an earlier meta-wiki prototype.

This knowledge base follows Andrej Karpathy's **3-layer LLM Wiki architecture**:

1. **Layer 1 — Raw Sources (Immutable)**: All tracked repository materials (`README.md`, `chapter_8_az.*`, `Chapter_7.pdf`, `Chapter_8.pdf`, `1660642748.pdf`, `figure_8_*`, `.obsidian/*`, and historical `HEAD` files) are read-only ground truth. Cataloged in [wiki/raw/README.md](wiki/raw/README.md).
2. **Layer 2 — The Wiki (`wiki/`)**: Persistent, bilingual (English + Azerbaijani), cross-linked Markdown knowledge layer compiled and maintained by LLM agents under `wiki/`:
   - [wiki/index.md](wiki/index.md) — Complete content catalog
   - [wiki/overview.md](wiki/overview.md) — High-level architectural and domain summary
   - [wiki/log.md](wiki/log.md) — Append-only chronological operation log
   - [wiki/raw/README.md](wiki/raw/README.md) — Layer 1 inventory and skip-worktree metadata
   - `wiki/entities/` — Catalogs of chapters, translators, and compiled Chapter 8 / Obsidian artifacts
   - `wiki/concepts/` — Domain pages for Matrix Factorization, Weighted/Nonlinear/GLRM methods, and Azerbaijani ML terminology
   - [wiki/syntheses/knowledge-map.md](wiki/syntheses/knowledge-map.md) — Synthesis & Obsidian reading map
3. **Layer 3 — The Schema (`AGENTS.md`, `CLAUDE.md`)**: Operational rules, safety constraints, YAML frontmatter standard, bilingual policy, and linking rules.

### 2. CRITICAL Skip-Worktree Safety Protocol (Zero-Disk Archive)
- This repository is a **blobless partial clone** with Git `skip-worktree` enabled across all 45 tracked files so large PDFs and media remain in iCloud/GitHub (`iCloud-LinearAlgebra_N_Optimization_4_ML_AZE`) instead of local SSD.
- **NEVER** run `git checkout`, `git reset --hard`, or open iCloud binary/PDF files directly on disk.
- **ONLY** inspect tracked structure and small text/Markdown files using read-only Git commands:
  - `git -c core.quotePath=false -C <repo> ls-tree -r --name-only HEAD`
  - `git -C <repo> show HEAD:<small_text_or_md_path>`
- **NEVER** fabricate contents of unread PDFs, DOCX files, or missing chapters (`Chapter_1`–`Chapter_6`, `Chapter_9`, `Chapter_11`). Document only verified filenames, commit history, and inspected text (`README.md`, `chapter_8_az.md`, `chapter_8_az.typ`, `HEAD:wiki/*`).
- **NEVER** run `git commit` or `git push` autonomously, and never modify existing Layer 1 source files.

### 3. Core Wiki Operations
1. **Ingest**: Inspect new text sources safely via `git ls-tree` / `git show` (or new local `.md` inputs), extract verified facts without modifying raw sources, update/create entity & concept pages in EN + AZ, update [wiki/index.md](wiki/index.md), and append to [wiki/log.md](wiki/log.md).
2. **Query**: Consult [wiki/index.md](wiki/index.md) and [wiki/syntheses/knowledge-map.md](wiki/syntheses/knowledge-map.md) first, follow relative links across `entities/` and `concepts/`, cite exact tracked paths, and file valuable syntheses back into `wiki/syntheses/`.
3. **Lint**: Verify zero orphan pages in Obsidian Graph View, validate all relative markdown links, enforce EN + AZ parity in every `.md` file, and flag any unverified claims or stale index counts.

### 4. Formatting, Bilingual & Linking Conventions
- **Bilingual Rule**: Every wiki `.md` file must include complete, structured sections in both `## 🇬🇧 English` and `## 🇦🇿 Azərbaycan dili`.
- **YAML Frontmatter**: Every file requires `title`, `repo`, `organization`, `type`, `languages: [en, az]`, `tags`, `created`, and `updated`.
- **Obsidian Linking**: Use standard relative Markdown links `[Label](relative/path.md)` (wrapped in code: `` `[Label](relative/path.md)` ``) so every page connects bidirectionally with zero orphans.

---

## 🇦🇿 Azərbaycan dili

### 1. Repozitoriyanın Məqsədi və Üçqatlı Arxitektura (Karpathy LLM Wiki)
`LinearAlgebra_N_Optimization_4_ML_AZE` Çaru C. Aqqarvalın *Linear Algebra and Optimization for Machine Learning* (Springer Nature Switzerland AG, 2020) kitabının birgə Azərbaycan dilinə tərcümə və tədris arxividir. Burada 8-ci Fəslin (*Matris Faktorizasiyası*) Markdown/Typst/DOCX/PDF qaralamaları, 7 və 8-ci fəsil PDF-ləri, diaqramlar, Obsidian konfiqurasiyası və ilkin meta-viki prototipi yer alır.

Bu bilik bazası Andrej Karpatinin **3 qatlı LLM Wiki arxitekturası** üzərində qurulub:

1. **Qat 1 — Xam Mənbələr (Dəyişdirilməz)**: İzlənilən bütün repozitoriya materialları (`README.md`, `chapter_8_az.*`, `Chapter_7.pdf`, `Chapter_8.pdf`, `1660642748.pdf`, `figure_8_*`, `.obsidian/*` və `HEAD`-dəki tarixi fayllar) toxunulmaz ilkin mənbədir ([wiki/raw/README.md](wiki/raw/README.md)).
2. **Qat 2 — Viki (`wiki/`)**: LLM agentləri tərəfindən `wiki/` qovluğunda saxlanılan ikidilli (İngilis + Azərbaycan) və qarşılıqlı keçidli Markdown bilik qatı.
3. **Qat 3 — Sxem (`AGENTS.md`, `CLAUDE.md`)**: Əməliyyat qaydaları, skip-worktree təhlükəsizlik protokolu, YAML başlıq standartı, ikidilli siyasət və Obsidian keçid qaydaları.

### 2. KRİTİK Skip-Worktree Təhlükəsizlik Protokolu (Sıfır Disk Arxivi)
- Bu repozitoriya **blobsuz qismən klon**dur (blobless partial clone) və izlənilən bütün 45 fayl üçün `skip-worktree` aktivdir; ağır PDF və media faylları lokal SSD əvəzinə iCloud/GitHub-da (`iCloud-LinearAlgebra_N_Optimization_4_ML_AZE`) saxlanılır.
- **HEÇ VAXT** `git checkout`, `git reset --hard` icra etməyin və diskdə iCloud ikili/PDF fayllarını açmayın.
- **YALNIZ** oxumaq üçün təhlükəsiz Git əmrlərindən istifadə edin:
  - `git -c core.quotePath=false -C <repo> ls-tree -r --name-only HEAD`
  - `git -C <repo> show HEAD:<kiçik_mətn_və_ya_md_yolu>`
- Oxunmamış PDF, DOCX və ya repoda olmayan fəsillərin məzmununu **HEÇ VAXT** uydurmayın.
- **HEÇ VAXT** avtomatik `git commit` və ya `git push` etməyin və mövcud Qat 1 mənbə fayllarını dəyişdirməyin.

### 3. Əsas Viki Əməliyyatları
1. **Ingest (Daxiletmə)**: Yeni mənbələri `git ls-tree` / `git show` ilə yoxlayın, faktları EN + AZ dillərində entity və konsept səhifələrinə köçürün, [wiki/index.md](wiki/index.md)-i yeniləyin və [wiki/log.md](wiki/log.md)-a qeyd əlavə edin.
2. **Query (Sorğu)**: Əvvəlcə [wiki/index.md](wiki/index.md) və [wiki/syntheses/knowledge-map.md](wiki/syntheses/knowledge-map.md) səhifələrinə baxın, əlaqəli səhifələri oxuyub mənbəyə istinadla cavab hazırlayın və dəyərli sintezləri `wiki/syntheses/` qovluğuna yazın.
3. **Lint (Yoxlama)**: Obsidian Qraf Görünüşündə yetim (keçidsiz) səhifə olmadığını yoxlayın, bütün nisbi keçidləri test edin və hər səhifədə EN + AZ balansını təsdiqləyin.
