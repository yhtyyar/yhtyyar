# Yhtyyar Kadyrov

**QA Engineer · Android, Android TV · video streaming (IPTV/OTT)**

I test streaming apps on Android phones and Android TV, and also on iOS, Smart TV and web: live TV, catch-up,
VOD, subscriptions and ads. I look for the cause of a defect in traffic, logs and data, so a developer gets a bug
with evidence. I write UI autotests in Kotlin with Kaspresso.

- **Now:** QA Engineer at [LimeX](https://limexltd.com/) (Lime HD online TV apps) since May 2025; more than two
  years in QA overall
- **Strongest in:** player and streams (HLS, DRM, ExoPlayer), ads (VAST, VPAID, SCTE-35 mid-rolls), analytics
  events, subscriptions and payments
- **Background:** PhD student in organic chemistry, which explains the ML side project below

## Main projects

### [VLC for Android: UI autotests](https://github.com/yhtyyar/vlc-android-autotests) · Kotlin, Kaspresso

Autotests for the open-source VLC player, written as manual-tester scenarios with numbered steps.

- Two suites: phone, and Android TV driven by the remote, both on an emulator in GitHub Actions
- Every player control is checked twice: what the screen shows and what the playback service did
- No sleeps and no retries: a test that hangs is a failed test
- A mutation run breaks the player controls on purpose and shows which tests notice

### [Autotests for a live TV website](https://github.com/yhtyyar/russia-tv-autotests) · Python, Playwright, pytest · [report](https://yhtyyar.github.io/russia-tv-autotests/allure/)

- Unit, component, HTTP integration and browser end-to-end layers
- When the site answers a CI runner with an anti-bot page, the test is skipped with a reason. It does not pass on a
  captcha page, and it still fails on a real redirect loop

## Other projects

| Project | What it shows | Stack |
|---|---|---|
| [demoqa-playwright](https://github.com/yhtyyar/demoqa-playwright) · [report](https://yhtyyar.github.io/demoqa-playwright/) | UI and API test framework: Page Object Model, response contracts, accessibility baseline, three browsers in CI | Python, Playwright, pytest, pydantic, axe-core, Allure |
| [k6-performance-testing](https://github.com/yhtyyar/k6-performance-testing) · [report](https://github.com/yhtyyar/k6-performance-testing/blob/main/docs/REPORT.md) | Load, stress, spike and soak tests with a threshold per endpoint. A 20-minute run exposes a slow query that a 5-minute run hides; after the fix p95 drops from 2787 to 3.0 ms | k6, TypeScript, Docker |
| [pole_chudes](https://github.com/yhtyyar/pole_chudes) · [play](https://yhtyyar.github.io/pole_chudes/) | Browser word game with end-to-end tests on desktop and mobile; deploy waits for green tests | TypeScript, React, Playwright |
| [tb_drug_discovery](https://github.com/yhtyyar/tb_drug_discovery) | ML pipeline for anti-tuberculosis drug discovery, from my chemistry background | Python, RDKit, PyTorch |

## Tools

- **Mobile and TV:** Android Studio, ADB, logcat, Crashlytics, TestFlight
- **Traffic and API:** Charles Proxy, mitmproxy, Postman, Swagger
- **Automation:** Kotlin + Kaspresso + UiAutomator, Python + Playwright + pytest, k6, Allure
- **CI:** GitHub Actions, GitLab CI, Jenkins
- **Languages:** Russian (native), English (B1)

## How I use AI

The code in these repositories is written with an AI assistant (Claude Code). The test design, the review, the
debugging on a device and the conclusions are mine.

## Contact

[Telegram @yhtyyar_kadyrov](https://t.me/yhtyyar_kadyrov) · [yhtyyar.kadyrov@yandex.ru](mailto:yhtyyar.kadyrov@yandex.ru) · open to remote QA roles
