---
description: December 16, 2026
---

# What's New With 7.3.0

TestBox 7.3.0 makes **code coverage** easy on BoxLang. Coverage is built on BoxLang's own code profiler, so there is nothing to install and no license to buy. You get a coverage percentage in your reports, a browsable HTML report, and Cobertura, LCOV and SonarQube files for your CI. The BoxLang CLI runner gets coverage flags, and there is a new guide for publishing coverage from your pipeline.

## Highlights

* **[Code coverage on BoxLang](#code-coverage-on-boxlang)** with the built-in code profiler.
* **[Cobertura and LCOV reports](#cobertura-and-lcov-reports)** for GitHub Actions, Codecov, GitLab, Azure DevOps and more.
* **[Coverage flags on the CLI runner](#coverage-flags-on-the-cli-runner)**: `./run --coverage`.
* **[Code Coverage in CI](#code-coverage-in-ci)**, a guide with artifacts, job summaries and pull request comments.

## Code Coverage On BoxLang

{% hint style="info" %}
Code coverage requires BoxLang with the code profiler enabled. On CFML engines the coverage settings are ignored and no coverage report is produced.
{% endhint %}

Start BoxLang with `BOXLANG_CODEPROFILERENABLED=true`, enable coverage, and run your tests. The percentage shows in the console, text, mintext, CodexWiki and HTML reporters, and the Code Coverage Browser shows which lines ran.

![The Code Coverage Browser](../../.gitbook/assets/code-coverage-browser.png)

The browser, the coverage card in the HTML reporters and the standalone coverage report share the TestBox reporter look, with folder roll-ups, filters, per-line hit counts, Prism highlighting and a next missed line shortcut. The `coverageThresholds` option sets the good and bad marks that color them.

See [Running Code Coverage](../../digging-deeper/code-coverage/running-code-coverage.md) and [Configuring Code Coverage](../../digging-deeper/code-coverage/configuring-code-coverage.md).

## Cobertura And LCOV Reports

Two new report files join the SonarQube XML. Set an absolute path for each and TestBox writes them at the end of the run.

```markup
<bx:param name="url.coverageCoberturaXMLOutputPath" default="#expandPath( '/tests/results/coverage/cobertura.xml' )#">
<bx:param name="url.coverageLcovOutputPath"         default="#expandPath( '/tests/results/coverage/lcov.info' )#">
```

From code, use the `cobertura.XMLOutputPath` and `lcov.outputPath` coverage options. The report writers now create the output folder when it does not exist.

## Coverage Flags On The CLI Runner

The BoxLang CLI runner supports coverage:

```bash
BOXLANG_CODEPROFILERENABLED=true ./testbox/bin/run \
    --directory=tests.specs \
    --coverage \
    --coverage-path=./src \
    --coverage-cobertura-path=tests/results/coverage/cobertura.xml
```

The flags are `--coverage`, `--coverage-path`, `--coverage-whitelist`, `--coverage-blacklist`, `--coverage-browser-dir`, `--coverage-sonarqube-path`, `--coverage-cobertura-path` and `--coverage-lcov-path`.

## Code Coverage In CI

The new [Code Coverage in CI](../../digging-deeper/ci/code-coverage-in-ci.md) guide shows how to turn coverage on in a pipeline, upload the reports as artifacts, add a summary to the run and comment the percentage on pull requests.

## Bug Fixes

{% hint style="warning" %}
**Changed in TestBox 7.3:** the SonarQube coverage XML no longer throws `Key [XMLChildren] can only be use with an Element node, but you have a [DOCUMENT] node here` on BoxLang.
{% endhint %}
