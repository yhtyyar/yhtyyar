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
| [**hls-probe**](https://github.com/yhtyyar/hls-probe) | CLI that checks HLS streams the way QA does before a channel goes on air: playlists, bitrate ladder, segment timeline, live window; JSON/JUnit output for CI; 123 tests, 100% coverage | Python · httpx · pytest · RFC 8216 |
| [**SysMetrics**](https://github.com/yhtyyar/SysMetrics) | Android TV system monitor (CPU, RAM, temperature overlay); 160+ unit and 30+ instrumented tests; 7 bugs found by exploratory testing on a TV emulator and fixed | Kotlin · MVVM · Hilt · JNI · MockK |
| [**demoqa-playwright**](https://github.com/yhtyyar/demoqa-playwright) · [report](https://yhtyyar.github.io/demoqa-playwright/) | UI + API automation framework, 159 tests: role-based POM, API layer with pydantic contracts, hybrid API→UI tests, network mocking (`page.route`), drag and drop, known site defects as strict xfail; CI reruns only infrastructure errors and lists every rerun; Chromium/Firefox/WebKit, Docker, Allure on GitHub Pages | Python · Playwright · pytest · pydantic · mypy strict · Allure |
| [**russia-tv-autotests**](https://github.com/yhtyyar/russia-tv-autotests) · [report](https://yhtyyar.github.io/russia-tv-autotests/allure/) | Async test suite for a live streaming website: contract (robots/sitemap), component, HTTP integration and browser e2e; anti-bot guard that skips with a reason instead of failing or passing on a captcha page, and fails on a real redirect loop; Allure history on GitHub Pages | Python · Playwright (async) · pytest · Allure |
| [**pole_chudes**](https://github.com/yhtyyar/pole_chudes) · [play](https://yhtyyar.github.io/pole_chudes/) | Browser word game with a 137-test Playwright e2e suite (POM, fixtures) running in CI on desktop and mobile | TypeScript · React · Playwright |
| [**tb_drug_discovery**](https://github.com/yhtyyar/tb_drug_discovery) | ML pipeline for anti-TB drug discovery: QSAR baseline (ROC-AUC 0.94 hold-out) → GNN → generative models; 456 tests in CI | Python · RDKit · PyTorch · scikit-learn |

## Toolbox

- **Automation:** Playwright (Python/TS), pytest, Kaspresso/Espresso, JUnit, MockK, Postman, REST API testing
- **CI & infra:** GitHub Actions, GitLab CI, Jenkins, Docker, Allure
- **Analysis:** Charles Proxy, ADB/logcat, SQL (PostgreSQL, ClickHouse), HLS/m3u8 stream diagnostics
- **Process:** test design (BVA, equivalence partitioning), regression strategy, Jira, TestRail, Confluence
- **Languages:** Python, Kotlin, TypeScript, Java · Russian (native), English (B1)

## Contact

[Telegram @kadyrovqa](https://t.me/kadyrovqa) · [yhtiyar2017@yandex.ru](mailto:yhtiyar2017@yandex.ru) · open to remote QA Automation / SDET roles
