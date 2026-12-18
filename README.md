<p align="center"><img src="assets/hero.svg" alt="Google Ads Autopilot: Audit, mine search terms, diagnose CPA and build campaigns that can learn" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/skills-7-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/version-0.5.5-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <img src="https://img.shields.io/badge/license-MIT-0B0B14?style=for-the-badge&labelColor=1a1a2e"> <a href="https://runable.com"><img src="https://img.shields.io/badge/best_on-Runable-6D28D9?style=for-the-badge&labelColor=1a1a2e"></a></p>

<h3 align="center">Audit, mine search terms, diagnose CPA and build campaigns that can learn.</h3>
<p align="center">Skills that make the call, show the number behind it,<br>and never publish, send or spend without a person.</p>

<p align="center"><a href="#-install-in-10-seconds"><b>Install</b></a> &nbsp;·&nbsp; <a href="#the-skills"><b>Skills</b></a> &nbsp;·&nbsp; <a href="#see-what-you-get"><b>Sample output</b></a> &nbsp;·&nbsp; <a href="#run-it-on-runable"><b>Runable</b></a> &nbsp;·&nbsp; <a href="#-all-packs"><b>All packs</b></a></p>

<br>

## ⚡ Install in 10 seconds

```bash
npx skills add chetnaio/google-ads-autopilot
```

<table>
<tr><td>🟣 <b>Runable</b></td><td>Say <i>"install the skills from github.com/chetnaio/google-ads-autopilot"</i> in any chat. They're saved to your account and used everywhere.</td></tr>
<tr><td>🟠 <b>Claude Code</b></td><td><code>/plugin marketplace add chetnaio/google-ads-autopilot</code> then <code>/plugin install google-ads-autopilot</code></td></tr>
<tr><td>⚪ <b>Cursor · Codex · Gemini CLI</b></td><td><code>npx skills add chetnaio/google-ads-autopilot</code>, or copy a folder from <code>skills/</code></td></tr>
</table>

> [!TIP]
> Start with `brand-context`. It writes `./brand/` once and every other skill reads it, so you never explain your product twice.

<br>

<a id="the-skills"></a>
<img src="assets/h-the-skills.svg" width="100%" alt="The skills">

<p align="center"><a href="skills/marketing-ground-rules/SKILL.md"><img src="assets/cards/marketing-ground-rules.svg" width="49%" alt="marketing-ground-rules: Shared rules: claim gate, data labels, count only what you saw, nothing goes live without a person, dated facts"></a> <a href="skills/brand-context/SKILL.md"><img src="assets/cards/brand-context.svg" width="49%" alt="brand-context: Start here. Writes ./brand/ (product, buyer words, voice, proof, competitors) that every other skill reads"></a></p>
<p align="center"><a href="skills/google-ads-audit/SKILL.md"><img src="assets/cards/google-ads-audit.svg" width="49%" alt="google-ads-audit: Measurement first, then the 3 to 5 Google Ads fixes worth the most money this week"></a> <a href="skills/google-search-terms/SKILL.md"><img src="assets/cards/google-search-terms.svg" width="49%" alt="google-search-terms: Waste themes, negative lists ready to paste, new exact-match winners, PMax brand leakage"></a></p>
<p align="center"><a href="skills/google-ads-campaign-build/SKILL.md"><img src="assets/cards/google-ads-campaign-build.svg" width="49%" alt="google-ads-campaign-build: Search-first build with a budget that can learn, intent structure, RSA assets and a 30-day plan"></a> <a href="skills/cpa-spike-diagnosis/SKILL.md"><img src="assets/cards/cpa-spike-diagnosis.svg" width="49%" alt="cpa-spike-diagnosis: &quot;CPA went up&quot;: splits the rise into CPM, CTR and CVR with shares that add to 100%"></a></p>
<p align="center"><a href="skills/ad-copy-variants/SKILL.md"><img src="assets/cards/ad-copy-variants.svg" width="49%" alt="ad-copy-variants: RSA, Meta, LinkedIn and X copy, one change per variant, inside character limits"></a></p>

<details>
<summary><b>🧮 4 scripts do the maths</b>, plain Python with nothing to install</summary>

<br>

| Script | Does |
|---|---|
| `scripts/budget_math.py` | How many ads or cells a budget can actually judge |
| `scripts/cpa_split.py` | CPA change split into CPM, CTR and CVR |
| `scripts/char_check.py` | Ad copy character limits per platform |
| `scripts/claim_check.py` | Opens every linked source in a draft and checks the quote and numbers are really there |

</details>

<br>

<a id="see-what-you-get"></a>
<img src="assets/h-see-what-you-get.svg" width="100%" alt="See what you get">

```markdown
## Google Ads audit · last 30 days vs 30 before

The read: ₹41,000 spent on searches that never convert. Fix 1 alone saves ~₹14,000 a month.

| # | Fix | Proof | Worth | Time |
|---|---|---|---|---|
| 1 | Add 2 negative lists (jobs, free) | 312 terms, ₹14,200, 0 conv | ₹14k/mo | 20 min |
| 2 | Exclude brand from PMax | 38% of PMax conv are brand | true CPA | 10 min |
| 3 | Split budget-limited campaign | lost IS (budget) 41% | +60 conv | 15 min |

Measurement: ✓ one primary conversion · ✗ enhanced conversions off
```

**Say this to your agent:**

| | |
|:-:|---|
| 1 | *Audit my Google Ads account. Here are the last 60 days of exports* |
| 2 | *Find wasted spend in this search terms report and give me negatives to paste* |
| 3 | *CPA went from ₹1,400 to ₹2,300 last week. Why?* |
| 4 | *Plan a Search campaign for our AI website builder in India at ₹3,000 a day* |

<br>

<a id="run-it-on-runable"></a>
<img src="assets/h-run-it-on-runable.svg" width="100%" alt="Run it on Runable">

<p align="center"><a href="https://runable.com"><img src="assets/runable.svg" width="100%" alt="Best on Runable: every top model, 3,000+ plugins, a real browser, ad launches, creative and schedules"></a></p>

The skills work in any agent. On [Runable](https://runable.com) they go further: it reads your live ad accounts, checks real AI answers in a browser, launches the campaign it planned, makes the creative straight from the test matrix, and re-runs the monitors every week without you asking.

<br>

<img src="assets/h-how-they-think.svg" width="100%" alt="How they think">

| | Rule | In practice |
|:-:|---|---|
| 🎯 | **Decide, don't list** | Every skill ends with one read and one move, not 40 best practices |
| 🏷️ | **Every number is labelled** | `OBSERVED` from your data · `ESTIMATED` from a tool · `MODEL KNOWLEDGE` unverified |
| 📅 | **Facts expire** | Platform facts carry a `checked` date and a `good-for` window, and stale ones get refreshed first |
| ✋ | **A person ships it** | Campaigns built paused, posts as drafts, fixes proposed. Nothing goes live alone |
| 📁 | **Files, not chat** | Output lands in `./campaigns/` and `./brand/` so the next skill builds on it |

<br>

## 🧩 All packs

<table><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/one-person-marketing-team"><b>🧩 one-person-marketing-team</b></a><br><sub>Everything, 33 skills</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/get-cited-by-chatgpt"><b>🤖 get-cited-by-chatgpt</b></a><br><sub>Get named and cited by ChatGPT, Perplexity, Gemini and AI Overviews</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/outrank-anyone"><b>🗺️ outrank-anyone</b></a><br><sub>Keyword plans, briefs, programmatic pages and technical checks that make a decision</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/google-ads-autopilot"><b>🔎 google-ads-autopilot</b></a><br><sub>Audit, mine search terms, diagnose CPA and build campaigns that can learn</sub><br><sub><b>← you are here</b></sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/meta-ads-autopilot"><b>📱 meta-ads-autopilot</b></a><br><sub>Facebook and Instagram ads where the creative does the targeting</sub></td><td align="center" width="33%"><a href="https://github.com/chetnaio/fix-my-landing-page"><b>⚖️ fix-my-landing-page</b></a><br><sub>Positioning, landing pages, A/B maths and posts that earn the click</sub></td></tr><tr><td align="center" width="33%"><a href="https://github.com/chetnaio/pipeline-on-autopilot"><b>🧲 pipeline-on-autopilot</b></a><br><sub>Signal-based outbound, DMs, tracking, attribution and the stack that moves leads</sub></td></tr></table>

## 🔄 Updating

This pack is built from [one-person-marketing-team](https://github.com/chetnaio/one-person-marketing-team), so changes land there first. I use these on real work every week. When one gets something wrong, I fix it, bump its `version`, add a changelog line and commit as `skill-name: what changed`. ⭐ Star or watch to get updates.

<br>

<p align="center"><sub>Made by <a href="https://github.com/chetnaio"><b>Chetna Sharma</b></a> · MIT License</sub></p>
