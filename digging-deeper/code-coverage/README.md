---
icon: lighthouse
metaLinks:
  alternates:
    - https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/digging-deeper/introduction
---

# Code Coverage

When writing tests for an app or library, it's generally regarded that more tests is better since you're covering more functionality and more likely to catch regressions as they happen.  This is true, but more specifically, it's important that your tests run _as much code_ in your project as possible.  Tests obviously can't check code that they doesn't run! &#x20;

With BDD, there is not a one-to-one correlation between a test and a unit of code.  You may have a test for your login page, but how do you know if all the `else` blocks in your if statements or `case` blocks in your switch statements were run?  Was your error routine tested?  What about optional features, or code that only kicks in on the 3rd Tuesday of months in the springtime?  These can be difficult questions to answer just by staring at the results of your tests.  The answer to this is Code Coverage.

## Code Coverage

Code coverage does not replace your tests nor does it change how you write your tests.  It's additional metrics gathered by the testing framework _while your tests are running_ that actually tracks what lines of code were executed and what lines of code didn't get run.  Now you can finally see how much code in your app is "covered" by your tests and what code is currently being untested. &#x20;

TestBox supports code coverage statistics out-of-the box with no changes to your test suite and you can capture the data in a handful of ways, including a Coverage Browser report which visualizes every file in your code and shows you what lines executed and what lines didn't.

![The coverage card at the top of a TestBox report: coverage ring, threshold chips, report paths and your best and worst covered files](../../.gitbook/assets/code-coverage-results-card.png)

![The Code Coverage Browser lists every tracked file with its coverage](../../.gitbook/assets/code-coverage-browser.png)

## Requirements

{% hint style="info" %}
Code coverage requires BoxLang with its built-in code profiler enabled. On CFML engines (Lucee and Adobe ColdFusion) the coverage settings are ignored: tests run as usual, and no coverage report is produced.
{% endhint %}

* TestBox 7.3+
* BoxLang 1.x with the code profiler turned on (`BOXLANG_CODEPROFILERENABLED=true`)

There is nothing else to install and no license to buy. BoxLang's profiler counts how many times each line of your code runs, and TestBox turns those counts into reports.

## What You Get

* A coverage percentage in the console, text, mintext, CodexWiki and HTML reports.
* The **Code Coverage Browser**, a self-contained HTML site in the same style as the TestBox reporters, with light and dark themes. It groups files by folder with roll-up percentages, filters by name or coverage level, highlights the source with Prism and shows the hit count of every line. Press `N` on a file page to jump to the next missed line.
* **Cobertura XML**, **LCOV** and **SonarQube** files you can feed to CI tools and code quality services. See [Export Formats](#export-formats).
* A [CI integration](../ci/code-coverage-in-ci.md): a coverage comment on every pull request, a summary on the run and the full report as a build artifact.

![Every line is marked as covered or not covered](../../.gitbook/assets/code-coverage-file.png)

![Browsing a coverage report: filter, fold folders, open a file and jump between missed lines](../../.gitbook/assets/code-coverage-demo.gif)

The HTML reporters show a coverage card above the results, with a link to the browser, the report files and the best and worst covered files.

![The coverage card in the HTML reporter](../../.gitbook/assets/code-coverage-results-card.gif)

The CLI runner prints the total and writes the same reports.

![Running the BoxLang CLI runner with coverage](../../.gitbook/assets/code-coverage-runner.gif)

## Export Formats

The Coverage Browser is for people. The export files are for machines. A report you can only open on your laptop cannot fail a build, comment on a pull request or show a trend, so write one or more of these files and let your tools read them.

| Format | File | Write it with | What it is for |
| --- | --- | --- | --- |
| **Cobertura XML** | `cobertura.xml` | `--coverage-cobertura-path` | The most widely read format. GitHub Actions coverage summaries and pull request comments, Codecov, GitLab, Azure DevOps and Jenkins |
| **LCOV** | `lcov.info` | `--coverage-lcov-path` | Codecov, Coveralls, and editor extensions that paint covered lines in the gutter |
| **SonarQube XML** | `sonar.xml` | `--coverage-sonarqube-path` | SonarQube and SonarCloud quality gates |
| **Coverage Browser** | `browser/` folder | `--coverage-browser-dir` | Reading the report yourself. Keep it as a build artifact so anyone can download it and browse offline |

Why you want them:

* **Gate your pull requests.** Turn the percentage into a status or a comment so a drop in coverage is seen before the merge.
* **Track the trend.** Services such as Codecov and SonarCloud keep the history, so you can see coverage rise or fall over time.
* **Keep your tools.** If your team already uses Sonar, GitLab or Jenkins, you do not need a new dashboard.
* **Share the evidence.** Upload the reports as artifacts so a reviewer can open the exact browser that your CI built.

```bash
BOXLANG_CODEPROFILERENABLED=true ./run --coverage \
    --coverage-cobertura-path=$PWD/tests/results/coverage/cobertura.xml \
    --coverage-lcov-path=$PWD/tests/results/coverage/lcov.info \
    --coverage-sonarqube-path=$PWD/tests/results/coverage/sonar.xml \
    --coverage-browser-dir=$PWD/tests/results/coverage/browser
```

{% hint style="success" %}
Ready to publish from your pipeline? [Code Coverage in CI](../ci/code-coverage-in-ci.md) has a complete GitHub Actions workflow with the pull request comment, the run summary, the artifacts and the Codecov and SonarQube hand-offs. Every option is listed in [Configuring Code Coverage](configuring-code-coverage.md).
{% endhint %}

Ready to try it? Start with [Running Code Coverage](running-code-coverage.md), then see [Code Coverage in CI](../ci/code-coverage-in-ci.md) to publish the reports from your pipeline.
