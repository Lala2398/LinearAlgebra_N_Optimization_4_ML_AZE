---
title: "CLAUDE — LLM Wiki Maintainer Instructions"
repo: "SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE"
organization: "SuleimanHajizadeh"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, claude, skip-worktree, obsidian]
created: 2026-12-20
updated: 2026-12-20
---

# CLAUDE.md — LLM Wiki Maintainer Specification

> See also: [AGENTS.md](AGENTS.md) · [Wiki Index](wiki/index.md) · [Overview](wiki/overview.md) · [Raw Sources](wiki/raw/README.md) · [Log](wiki/log.md)

---

## 🇬🇧 English

### Role & Scope
This file configures Claude Code and compatible LLM agents as disciplined maintainers of the **bilingual (EN + AZ) LLM Wiki** for `SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE`, replacing the earlier 2026-08-16 generic template in `HEAD` with domain-grounded rules for this repository.

### Three-Layer Architecture
- **Raw Sources**: Tracked files in Git `HEAD` (`README.md`, `chapter_8_az.*`, `Chapter_7.pdf`, `Chapter_8.pdf`, `1660642748.pdf`, `figure_8_*`, `.obsidian/*`, and historical `HEAD:wiki/*`). Read-only; never modify. Indexed in [wiki/raw/README.md](wiki/raw/README.md).
- **The Wiki (`wiki/`)**:
  - [wiki/index.md](wiki/index.md) — Central catalog linking every page
  - [wiki/overview.md](wiki/overview.md) — Project overview & translation context
  - [wiki/log.md](wiki/log.md) — Chronological audit trail (`## [YYYY-MM-DD] <op> | <title>`)
  - [wiki/entities/translation-chapters-catalog.md](wiki/entities/translation-chapters-catalog.md) — Chapter & translator roster
  - [wiki/entities/chapter-8-assets-and-pipeline.md](wiki/entities/chapter-8-assets-and-pipeline.md) — Chapter 8 source/diagram/Obsidian pipeline
  - [wiki/concepts/matrix-factorization-and-svd.md](wiki/concepts/matrix-factorization-and-svd.md) — Core MF, SVD, K-Means, ALS, NMF
  - [wiki/concepts/weighted-nonlinear-and-glrm-factorization.md](wiki/concepts/weighted-nonlinear-and-glrm-factorization.md) — Weighted, Logistic, MMMF, GLRM, FM
  - [wiki/concepts/azerbaijani-ml-terminology.md](wiki/concepts/azerbaijani-ml-terminology.md) — Verified AZ–EN terminology glossary
  - [wiki/syntheses/knowledge-map.md](wiki/syntheses/knowledge-map.md) — Reading path & Obsidian graph map
- **The Schema**: [AGENTS.md](AGENTS.md) and this file (`CLAUDE.md`).

### Skip-Worktree Safety Protocol (Mandatory)
1. Never run `git checkout`, `git reset --hard`, or open iCloud-offloaded binary/PDF files.
2. Only inspect repository structure and small text files with `git -c core.quotePath=false -C <path> ls-tree -r --name-only HEAD` and `git -C <path> show HEAD:<path>`.
3. Never invent content for unread PDFs (`1660642748.pdf`, `Chapter_7.pdf`, `Chapter_8.pdf`) or chapters absent from `HEAD`.
4. Never run `git commit` or `git push`.

### Operations (Ingest · Query · Lint) & Conventions
- **Ingest**: Read safe text diffs/trees -> update EN+AZ wiki pages -> update [wiki/index.md](wiki/index.md) -> append entry to [wiki/log.md](wiki/log.md).
- **Query**: Start at [wiki/index.md](wiki/index.md), follow relative links, cite exact tracked paths, and save reusable syntheses under `wiki/syntheses/`.
- **Lint**: Check for orphan nodes, broken relative links, missing EN or AZ sections, and outdated counts.
- **YAML Frontmatter**: Required on all files (`title`, `repo`, `organization`, `type`, `languages: [en, az]`, `tags`, `created`, `updated`).
- **Linking**: Use relative Markdown links `` `[Label](relative/path.md)` `` across all pages for a connected Obsidian Graph View.

---

## 🇦🇿 Azərbaycan dili

### Rol və Əhatə Dairəsi
Bu fayl Claude Code və uyğun LLM agentlərini `SuleimanHajizadeh/LinearAlgebra_N_Optimization_4_ML_AZE` repozitoriyasının **ikidilli (EN + AZ) LLM Vikisi** üçün intizamlı qoruyucu kimi konfiqurasiya edir və `HEAD`-dəki 2026-08-16 tarixli köhnə şablonu bu repozitoriyaya uyğun real qaydalarla əvəzləyir.

### Üçqatlı Arxitektura
- **Xam Mənbələr**: Git `HEAD`-də izlənilən fayllar (`README.md`, `chapter_8_az.*`, `Chapter_7.pdf`, `Chapter_8.pdf`, `1660642748.pdf`, `figure_8_*`, `.obsidian/*` və tarixi `HEAD:wiki/*`). Yalnız oxunaqlıdır; dəyişdirilməz. Kataloqu [wiki/raw/README.md](wiki/raw/README.md) səhifəsindədir.
- **Viki (`wiki/`)**: Bütün səhifələr [wiki/index.md](wiki/index.md)-də kataloqlaşdırılıb, [wiki/overview.md](wiki/overview.md) ümumi icmalı, [wiki/log.md](wiki/log.md) isə xronoloji jurnalı saxlayır.
- **Sxem**: [AGENTS.md](AGENTS.md) və bu fayl (`CLAUDE.md`).

### Skip-Worktree Təhlükəsizlik Protokolu (Məcburi)
1. Heç vaxt `git checkout`, `git reset --hard` icra etməyin və iCloud-da saxlanılan ikili/PDF fayllarını açmayın.
2. Yalnız `git -c core.quotePath=false -C <path> ls-tree -r --name-only HEAD` və `git -C <path> show HEAD:<path>` əmrlərindən istifadə edin.
3. Oxunmamış PDF-lər və `HEAD`-də olmayan fəsillər üçün məzmun uydurmayın.
4. `git commit` və ya `git push` icra etməyin.

### Əməliyyatlar (Ingest · Query · Lint) və Qaydalar
- **Ingest**: Təhlükəsiz mətn yoxlaması -> EN+AZ viki səhifələrinin yenilənməsi -> [wiki/index.md](wiki/index.md) və [wiki/log.md](wiki/log.md) yeniləməsi.
- **Query**: [wiki/index.md](wiki/index.md) üzərindən axtarış -> nisbi keçidlərlə oxuma -> mənbə istinadlı cavab və `wiki/syntheses/`-də saxlama.
- **Lint**: Yetim səhifələri, qırıq keçidləri, çatışmayan EN/AZ bölmələrini və köhnəlmiş statistikaları yoxlayın.
- **YAML Başlıq və Keçidlər**: Bütün səhifələrdə standart YAML frontmatter və nisbi Markdown keçidləri (`` `[Ad](nisbi/yol.md)` ``) məcburidir.
