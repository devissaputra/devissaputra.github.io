# Portfolio link audit: 27 December 2026

## Scope and result

Audited the repository at commit `2b9f1d0a95ed5567bfd09924ce38ee239ca77253`, enumerating every HTML file in the recursive Git tree, including the unindexed OULAD Evidence Lab. Extracted static link/resource references, resolved relative and percent-encoded paths, and compared case-sensitive targets and fragment IDs against the repository. Fetched all live HTML pages, checked available fragment IDs/names, requested internal resources (HEAD; GET for PDFs with page anchors), and requested deduplicated external HTTP(S) URLs using GET with redirects. The two preconnect origins and non-HTTP mailto/data references were excluded from HTTP testing.

| Check | Result |
|---|---:|
| Live HTML pages HTTP 200 | 13/13 |
| Internal references (including repeats) | 509 |
| Distinct referenced internal targets | 128 |
| Live internal non-HTML assets HTTP 200 | 116/116 |
| HTML fragment references valid in source and live pages | 122/122 |
| Internal PDF page references valid | 19/19 |
| External PDF page reference valid | 1/1 |
| Missing paths or anchors | 0 |
| External URLs (including 2 preconnect origins) | 199 |
| Deduplicated external HTTP(S) URLs requested | 197 |
| Initial external HTTP 200 | 187 |
| Initial external access/service errors | 10 |
| Recovered on retry | 2 |
| External HTTP 200 after retry | 189 |
| Remaining external access/service errors | 8 |
| Confirmed broken destinations | 0 |
| Explicit HTTP 429 responses | 0 |

## Pages crawled

| Page | Internal references | HTML fragment references | Distinct external URLs (including preconnect) |
|---|---:|---:|---:|
| `aieducation.html` | 58 | 10 | 80 |
| `aiengineering.html` | 56 | 5 | 57 |
| `doctoralstudy.html` | 34 | 19 | 22 |
| `experience.html` | 16 | 6 | 6 |
| `grant.html` | 23 | 15 | 13 |
| `index.html` | 22 | 8 | 17 |
| `instructionaldesign.html` | 52 | 18 | 8 |
| `learningdevelopment.html` | 152 | 10 | 27 |
| `lebenslauf.html` | 10 | 2 | 25 |
| `oulad-evidence-lab/index.html` | 1 | 0 | 2 |
| `publications.html` | 22 | 13 | 22 |
| `research.html` | 26 | 10 | 10 |
| `systemsengineering.html` | 37 | 6 | 22 |

The previous audit's DOI remediation remains in place. The Crossref record and alternate bibliographic archive both returned HTTP 200. No further confirmed broken destinations were identified; therefore no portfolio HTML or links were changed. The new Generative AI and Agentic Systems section was observed on the live Experience page.

## Access and service errors (not confirmed dead links)

| URL | HTTP status | Classification | Affected pages | Action |
|---|---|---|---|---|
| https://www.linkedin.com/in/devissaputra/ | 999 | Automated access refused | aieducation.html, aiengineering.html, doctoralstudy.html, experience.html, grant.html, index.html, instructionaldesign.html, learningdevelopment.html, publications.html, research.html, systemsengineering.html | Retain; recheck later |
| https://www.linkedin.com/in/devissaputra | 999 | Automated access refused | lebenslauf.html | Retain; recheck later |
| https://scholar.google.com/citations?user=EB5_ZRMAAAAJ&hl=en&oi=ao | 403 | Access refused | index.html | Retain; recheck later |
| https://scholar.google.com/citations?user=EB5_ZRMAAAAJ&hl=en | 403 | Access refused | lebenslauf.html | Retain; recheck later |
| https://doi.org/10.1038/sdata.2017.171 | 503 → 503 | Nature service unavailable after redirect and retry | aieducation.html | Retain; recheck later |
| https://doi.org/10.1007/BF00138871 | 503 → 503 | Springer service unavailable after redirect and retry | instructionaldesign.html | Retain; recheck later |
| https://doi.org/10.1111/j.1744-6570.1988.tb00632.x | 403 | Wiley access refused after DOI redirect | learningdevelopment.html | Retain; recheck later |
| https://informatika.stei.itb.ac.id/~rinaldi.munir/Stmik/2005-2006/Makalah2006/MakalahStmik2006-48.pdf | 503 → 503 | ITB service unavailable on both requests | grant.html, publications.html | Retain; recheck later |

## Recovered transient errors

- https://eric.ed.gov/?id=EJ1273917 (503 then 200).
- https://eric.ed.gov/?id=EJ400981 (503 then 200).

## Rate-limit results

No HTTP 429 was observed. LinkedIn 999 and Google Scholar 403 indicate access refusal, not a confirmed rate limit or broken destination. The 503 responses indicate service or intermediary access failures; the cause cannot be established from status alone.

## PDF anchor validation

- Capstone handbook: 56 pages, highest linked page 55.
- Curriculum handbook: 7 pages, linked page 2.
- Rocketversity project overview: 8 pages, linked page 6.
- THRIVE implementation report: 6 pages, linked page 1.
- Atlantis Press paper: 15 pages, linked page 14.

## Limitations

HTTP 200 establishes observed reachability, not full content authenticity or authorization. The audit did not execute JavaScript-dependent applications or recursively audit third-party websites, authenticate user accounts, send email, or verify each external source's scholarly claims. HEAD checks establish live asset response but do not validate entire file contents (except PDFs with page references, which were opened). Access errors are retained separately; no unverified replacement or broad link deletion was performed.


## Follow-up remediation (27 December 2026)

All four inaccessible academic destinations were replaced with independently checked alternatives. The original audit table above is retained as the historical baseline.

| Source | Previously observed status | Replacement | Verification |
|---|---|---|---|
| OULAD (Kuzilek et al., 2017) | 503 | https://api.crossref.org/works/10.1038/sdata.2017.171 | HTTP 200; exact DOI, title and authors verified. Bibliographic record, not full text. |
| Biggs (1996) | 503 | https://teaching.helsinki.fi/system/files/inline-files/Biggs1996_Article_EnhancingTeachingThroughConstr.pdf | HTTP 200; PDF opened, title, author, year and journal verified. |
| Baldwin and Ford (1988) | 403 | https://eric.ed.gov/?id=EJ371658 | HTTP 200; title, authors, year and ERIC record verified. Bibliographic record, not full text. |
| ITB undergraduate course paper (2006) | 503 | https://web.archive.org/web/20240910093740/https://informatika.stei.itb.ac.id/~rinaldi.munir/Stmik/2005-2006/Makalah2006/MakalahStmik2006-48.pdf | HTTP 200; five-page PDF opened, title and all three authors verified against the original citation. Updated in both Publications and Research. |

Profile link variants were consolidated to the existing canonical LinkedIn URL (trailing slash) and the existing Google Scholar English-language profile URL (removed the redundant `oi=ao` query parameter), without changing the profile identity.

### Remaining provider access blocks

| URL | Last observed status | Classification |
|---|---|---|
| https://www.linkedin.com/in/devissaputra/ | 999 | Provider refused automated retrieval. Both slash variants redirect to the same profile. |
| https://scholar.google.com/citations?user=EB5_ZRMAAAAJ&hl=en | 403 | Provider refused automated retrieval; simplified query variant also returned 403. |

No academic destination from the previously reported error set remains linked to an inaccessible URL. The two profile destinations remain legitimate intended profile links and are retained. No attempt was made to bypass provider protections. No HTTP 429 was observed.

Changes were committed to main and all seven modified files were fetched back and compared byte-for-byte against the intended source content. This is a targeted remediation, not a fresh full-network crawl; the original full audit totals above remain the historical baseline. Live publication may lag behind the repository commits.
