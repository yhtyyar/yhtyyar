# Yhtyyar Kadyrov

**QA Automation Engineer / SDET** · Android TV · IPTV/OTT · Web

I test video streaming products across web, Android, Android TV, Smart TV and desktop, and build the automation
around them: UI and API test frameworks, CI pipelines, stream-health tools and AI agents that help a QA team work faster.

- 🎯 **Now:** QA Engineer at an IPTV/OTT company (1.5+ years) — full-stack testing of web, mobile, TV and desktop clients
- 🤖 **Focus:** test automation that runs in CI, not on my laptop; AI agents (Claude Code) for test design, triage and reporting
- 🧪 **Background:** PhD candidate in organic chemistry — hence ML for drug discovery in my side projects

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [**VLC for Android — UI autotests**](https://github.com/yhtyyar/vlc-android-autotests) | UI test suite for the open-source VLC player, running on an Android emulator in GitHub Actions: screen objects, custom matchers, TC-001…TC-009, logcat/screenshots/video as artifacts, real app issues documented in FINDINGS | Kotlin · Kaspresso · Espresso · Android emulator CI |
| [**demoqa-playwright**](https://github.com/yhtyyar/demoqa-playwright) · [report](https://yhtyyar.github.io/demoqa-playwright/) | UI + API automation framework, 164 tests: role-based POM, API layer with pydantic contracts, hybrid API→UI tests, network mocking (`page.route`), drag and drop, known site defects as strict xfail; axe-core accessibility checks against a reviewed baseline; CI reruns only infrastructure errors and lists every rerun; Chromium/Firefox/WebKit, Docker, Allure on GitHub Pages | Python · Playwright · pytest · pydantic · axe-core · mypy strict · Allure |
| [**k6-performance-testing**](https://github.com/yhtyyar/k6-performance-testing) · [report](https://github.com/yhtyyar/k6-performance-testing/blob/main/docs/REPORT.md) | Load, stress, spike, soak and breakpoint tests for a Dockerised API: open workload model, per-endpoint SLO thresholds, Markdown/JUnit reports, latency charts from CSV. A deliberately planted N+1 query that a 20-minute run exposes and a 5-minute one does not (p95 16 ms at 5 min, 2787 ms at 20 min); before / index-only / after runs separate the effect of each fix: p95 2787 → 3.0 ms, flat. Every number in the report comes from a CI artifact | k6 · TypeScript · FastAPI · Docker · GitHub Actions |
| [**russia-tv-autotests**](https://github.com/yhtyyar/russia-tv-autotests) · [report](https://yhtyyar.github.io/russia-tv-autotests/allure/) | Async test suite for a live streaming website: contract (robots/sitemap), component and HTTP integration run in CI; the browser e2e layer does not, because the site serves GitHub runners a JS anti-bot challenge. The guard skips those tests with a reason instead of failing or passing on a captcha page, and still fails on a real redirect loop — the published Allure report shows the skips | Python · Playwright (async) · pytest · Allure |
| [**pole_chudes**](https://github.com/yhtyyar/pole_chudes) · [play](https://yhtyyar.github.io/pole_chudes/) | Browser word game with a 136-test Playwright e2e suite on desktop and mobile (POM, fixtures, role locators, no fixed sleeps) against the production build, 395 unit tests; 4 real app bugs found and covered by regression tests; deploy gated on green E2E | TypeScript · React · Playwright |
| [**tb_drug_discovery**](https://github.com/yhtyyar/tb_drug_discovery) | ML pipeline for anti-TB drug discovery: QSAR baseline (ROC-AUC 0.94 hold-out) → GNN → generative models; 468 tests, strict CI (mypy, bandit, property-based tests); a per-module status table says what is validated and what is exploratory, and code that could not work was deleted rather than shipped behind a warning | Python · RDKit · PyTorch · scikit-learn |

## Toolbox

- **Automation:** Playwright (Python/TS), pytest, Kaspresso/Espresso, JUnit, MockK, Postman, REST API testing
- **Performance:** k6 (TypeScript), workload modelling, SLO thresholds, latency analysis
- **CI & infra:** GitHub Actions, GitLab CI, Jenkins, Docker, Allure
- **Analysis:** Charles Proxy, ADB/logcat, SQL (PostgreSQL, ClickHouse), HLS/m3u8 stream diagnostics
- **Process:** test design (BVA, equivalence partitioning), regression strategy, Jira, TestRail, Confluence
- **Languages:** Python, Kotlin, TypeScript, Java · Russian (native), English (B1)

## Contact

[Telegram @yhtyyar_kadyrov](https://t.me/yhtyyar_kadyrov) · [yhtiyar2017@yandex.ru](mailto:yhtiyar2017@yandex.ru) · open to remote QA Automation / SDET roles
