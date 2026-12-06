# FlakyHunter

**A flaky-test detection platform.** A Selenium + TestNG suite runs every test many times against the same build, records each execution, and a Python/ML pipeline works out which tests can't be trusted, why they fail, and which are likely to fail next. A GitHub Actions workflow repeats this on a schedule and publishes a live dashboard to GitHub Pages.

**Live dashboard:** https://khushi-jha11.github.io/FlakyHunter/

## The problem

A *flaky* test passes and fails on the same code. Flaky tests waste CI time, hide real bugs, and teach teams to ignore red builds. They are hard to spot from a single run, but obvious in the history: same build, different outcomes.

## How it works

```mermaid
flowchart LR
    A[TestNG suite<br/>each test x N] -->|ResultListener| B[(data/results.csv<br/>1 row per execution)]
    B --> C[analyze.py]
    C --> D[Flakiness score<br/>+ verdict per test]
    C --> E[TF-IDF + KMeans<br/>failure root causes]
    C --> F[RandomForest<br/>next-run failure risk]
    D & E & F --> G[docs/index.html<br/>GitHub Pages]
    H[GitHub Actions<br/>every 6 hours] --> A
```

1. **Collect** - `RepeatTransformer` runs every `@Test` N times per build (`-Drepeat=N`). `ResultListener` writes one CSV row per execution: outcome, duration, failure type and message.
2. **Score** - per test: fail rate, *flip rate* (outcome changes between consecutive executions), *mixed-run rate* (runs where the same test both passed and failed), and duration variability. These combine into a 0-100 flakiness score and a verdict: `Stable`, `Suspect`, `Flaky`, `Consistently failing` (broken, not flaky) or `Insufficient data`.
3. **Explain** - failure messages are cleaned, vectorised with TF-IDF and clustered with KMeans (k chosen by silhouette score), then labelled: UI timing, element not interactable, assertion mismatch, and so on.
4. **Predict** - a RandomForest predicts whether the next execution of a test will fail from its recent history, evaluated on a chronological split (train on the past, test on the most recent 25%).
5. **Publish** - the workflow commits the history, rebuilds the dashboard and deploys it to GitHub Pages.

## Controlled chaos (ground truth)

The target app ([saucedemo.com](https://www.saucedemo.com)) is stable, so real flakiness would take months to appear. `FragileShopTests` therefore uses `Chaos.slowRender`, which hides an element for a random 0-2.5 s through an injected style rule while the test waits only 1.2 s. It is a genuine race in a real browser: whether the test fails depends on timing, not on a coin flip in the test code.

Each fragile test has a different probability, so the detector can be **validated against known answers**:

| Group | Tests | Expected behaviour |
|---|---|---|
| `stable` | 9 well-written tests (10 s explicit waits) | should be `Stable` |
| `chaos` | 5 fragile tests, roughly 13-33% failure rate | should be `Flaky` |
| `broken` | 1 test that always fails | should be `Consistently failing`, not `Flaky` |

The dashboard reports how many seeded tests were found and how many false alarms occurred. Turn the chaos off with `-Dchaos.enabled=false`.

## Honest notes on the ML

- On the seeded data the detector flags all fragile tests, raises no false alarms on stable tests, and separates "broken" from "flaky" (checked on synthetic history that mirrors the suite).
- The risk model is compared with a baseline that only uses each test's historical fail rate. Because the seeded failures are independent random events, **no model can beat that baseline here**, and the dashboard shows both numbers. The model earns its keep on real projects, where failures cluster (bad CI runs, environment drift, time of day).

## Tech stack

Java 17, Selenium 4, TestNG (annotation transformer, listeners, groups, parallel execution), Maven, Python 3, pandas, scikit-learn, Plotly, GitHub Actions, GitHub Pages.

## Project structure

```
FlakyHunter/
├── .github/workflows/flakyhunter.yml   # schedule -> run suite -> analyse -> deploy
├── pom.xml, testng.xml
├── src/main/java/com/flakyhunter/
│   ├── config/Config.java              # -D property reader
│   ├── driver/DriverFactory.java       # thread-local Chrome/Firefox
│   ├── chaos/Chaos.java                # controlled UI-render delays
│   └── pages/                          # Page Object Model: Login, Inventory, Cart, Checkout
├── src/test/java/com/flakyhunter/
│   ├── tests/                          # Stable / Fragile / Broken test classes
│   └── listeners/                      # RepeatTransformer, ResultListener, ResultStore
├── analysis/
│   ├── analyze.py                      # scoring + clustering + risk model + dashboard
│   └── generate_sample_data.py         # synthetic history for demos
├── data/results.csv                    # execution history (committed by CI)
└── docs/                               # dashboard served by GitHub Pages
```

## Run it locally

Requires Java 17+, Maven, Google Chrome and Python 3.10+.

```bash
git clone https://github.com/Khushi-jha11/FlakyHunter.git
cd FlakyHunter

# 1. run every test 5 times (headless) and record the history
mvn clean test -Drepeat=5

# 2. analyse the history and build the dashboard
pip install -r requirements.txt
python analysis/analyze.py

# open docs/index.html
```

Useful flags: `-Dheadless=false` (watch the browser), `-Dbrowser=firefox`, `-Dchaos.enabled=false`, `-Dchaos.wait.ms=1500`.

Want to see the dashboard without running a browser?

```bash
python analysis/generate_sample_data.py        # writes synthetic data/sample_results.csv
python analysis/analyze.py --input data/sample_results.csv --out docs
```

## Deploy it yourself

1. Push the repo to your GitHub account.
2. **Settings -> Pages** -> Source: **GitHub Actions**.
3. **Settings -> Actions -> General -> Workflow permissions** -> **Read and write permissions**.
4. Open the **Actions** tab, choose **FlakyHunter**, click **Run workflow**. After that it runs every 6 hours by itself.

The dashboard is empty on the first run and gets more accurate as history accumulates (the risk model needs about 150 executions, so after the first couple of runs).

## Ideas for next steps

- Quarantine detected flaky tests automatically (skip them in the main pipeline)
- Open a GitHub issue per flaky test
- Retry analyzer, and compare retry vs. no-retry pass rates
- Multi-browser matrix to find browser-specific flakiness

## License

MIT
