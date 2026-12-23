# Changelog

## 0.5.7 (2026-12-23)

- Ground rules: disclose AI-made people in ads under New York's law and California's, which starts 1 January 2027.
- `google-ads-campaign-build` reviews dynamic callouts, since Google can show one as a headline.

## 0.5.6 (2026-12-22)

- Ground rules: check Pennsylvania’s AI-ad disclosure rule before shipping synthetic creative.

## 0.5.5 (2026-12-18)

- `google-ads-audit` checks the Search insights report for spend where AI Max or PMax rewrote the headline or swapped the landing page and nothing converted.

## 0.5.4 (2026-12-17)

- `google-ads-audit` checks Demand Gen spend by channel and cuts the ones with no conversions via channel controls or channel prioritization.

## 0.5.3 (2026-12-14)

- Renamed from google-ads-skills to google-ads-autopilot. Old links and install commands redirect.

## 0.5.2 (2026-12-14)

- GitHub account renamed to chetnaio: install commands and links point to github.com/chetnaio.

## 0.5.1 (2026-12-14)

- Search facts now cover Google's AI clicks and CTR in Search Console (1 Dec) and the new `generativeAi` API scope (9 Dec), the planned shared AI-training opt-out, and December's spam and core updates.

## 0.5.0 (2026-12-14)

- Every skill now ends with a worked **Example** (what you ask, what comes back) and a **What it won't do** list, so you know the output and the edges before you install.
- **Quick mode** for `google-ads-audit`: a 2 to 15 minute snapshot when you just need to know if something is broken.
- New `scripts/claim_check.py`: opens every linked source in a draft and labels each claim VERIFIED, PARTIAL, UNVERIFIED or NOT CHECKED, and lists numbers with no source. Wired into `marketing-ground-rules`.

## 0.2.0 (2026-11-21)

First release of Google Ads Autopilot: 7 skills, 3 scripts.
