# Portfolio link audit — 26 December 2026

## Scope and method

Crawled all 13 HTML files in the complete Git tree at baseline commit `79a452dc9b498363cb96afb40f9749b137ab5602`, including the 12 sitemap pages and the deliberately unindexed OULAD Evidence Lab. Compared case-sensitive, decoded internal paths against that tree; fetched every HTML page, checked fragment IDs/names, verified linked PDF page ranges with PDF metadata, requested the linked internal assets, and fetched deduplicated external URLs (following redirects and checking available response titles/types). The audit assesses destinations, not execution of interactive applications, emails, or third-party content authenticity beyond the observed responses.

| Check | Result |
|---|---:|
| HTML pages live, HTTP 200 | 13/13 |
| Internal link/resource references, including repeats | 509 |
| Distinct referenced internal targets | 128 |
| Linked internal non-HTML assets, HTTP 200 | 116/116 |
| HTML fragment references valid | 122/122 |
| Internal PDF page fragments valid | 19/19 |
| External PDF page fragment valid | 1/1 (page 14 of 15) |
| Missing internal paths or fragment IDs | 0 |
| Distinct external URLs before remediation | 198 |
| Preconnect origins (not navigational destinations) | 2 |
| External URLs actually requested initially | 196 |
| Successful initial HTTP responses | 187 |
| Confirmed broken external destinations | 1 |
| Initial access/service errors | 8 |
| Recovered upon retry | 1 |
| Remaining access/service errors (URL variants counted separately) | 7 |
| Explicit HTTP 429 rate-limit responses | 0 |

Pages: `index.html`, `research.html`, `learningdevelopment.html`, `aieducation.html`, `aiengineering.html`, `systemsengineering.html`, `lebenslauf.html`, `instructionaldesign.html`, `publications.html`, `experience.html`, `grant.html`, `doctoralstudy.html`, `oulad-evidence-lab/index.html`.

The final page has `noindex,nofollow`; its absence from the sitemap is intentional and was left unchanged. Non-HTTP mailto and embedded data references were not tested as remote URLs. Google Fonts preconnect origins were not tested as ordinary pages; the actual linked stylesheet returned HTTP 200.

## Confirmed failure and remediation

- `https://doi.org/10.36352/jik.v4i01.23` (Publications and Lebenslauf) redirected to the publisher's article URL, which returned 404 on repeated checks. Direct publisher PDF URL variants also returned 404. The DOI is still registered and the metadata matches the publication. The two citations now link to [Crossref metadata](https://api.crossref.org/works/10.36352/jik.v4i01.23) and an [alternative bibliographic archive](https://www.virascience.com/en/archive/usulan-tata-letak-gudang-non-semen-menggunakan-metode-class-based-storage-di-pt-intiaga-sukses-abadi-cabang-medan/), each verified HTTP 200. The DOI, publication details and status are preserved; the archive is not represented as the publisher or a verified full-text copy.

Remediation commits: `eda5c5ff090c6ac61d553ee94baa9bdc1d33db03` and `3835a40a921fb6313cf7f917c0fd46eea56afe8c`.

After replacing the failed URL with two checked destinations, the resulting external inventory is 197 requestable distinct URLs: 190 successful responses (including the recovered ERIC request and the two replacement links), seven access/service errors, zero confirmed broken linked destinations. Two preconnect origins are excluded from this total.

## Access and service errors (not classified as broken)

| URL | HTTP | Classification | Action |
|---|---|---|---|
| https://www.linkedin.com/in/devissaputra/ | 999 | Automated access blocked | Retained |
| https://www.linkedin.com/in/devissaputra | 999 | Same profile, non-trailing-slash variant | Retained |
| https://scholar.google.com/citations?user=EB5_ZRMAAAAJ&hl=en&oi=ao | 403 | Automated access refused | Retained |
| https://scholar.google.com/citations?user=EB5_ZRMAAAAJ&hl=en | 403 | Same profile, query variant | Retained |
| https://doi.org/10.1038/sdata.2017.171 | 503 | Nature publisher unavailable after redirect and direct retry | Retained |
| https://doi.org/10.1007/BF00138871 | 503 | Springer publisher unavailable after redirect and direct retry | Retained |
| https://doi.org/10.1111/j.1744-6570.1988.tb00632.x | 403 | Wiley publisher access refused | Retained |

No explicit HTTP 429 responses were observed. A 403, 999 or 503 is not proof of a dead link; human-browser access may differ.

## Recovered transient error

`https://eric.ed.gov/?id=EJ400981` initially returned HTTP 503; a second request returned HTTP 200. Retained without change.

## Limitations

HTTP 200 establishes that a destination responded; the audit did not authenticate every external resource's contents, test user-specific sign-in, deliver mail, execute JavaScript-dependent applications, or recursively audit third-party websites. No broad link deletion was performed.
