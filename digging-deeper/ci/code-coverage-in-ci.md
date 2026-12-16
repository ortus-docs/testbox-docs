---
description: Run code coverage in your pipeline and publish the reports
---

# Code Coverage in CI

{% hint style="info" %}
Code coverage requires BoxLang with the code profiler enabled. On CFML engines the coverage settings are ignored, so run coverage on your BoxLang job and leave the CFML jobs as they are.
{% endhint %}

TestBox writes coverage as Cobertura XML, LCOV, SonarQube XML and a browsable HTML report. Your pipeline needs to do three things: turn the profiler on, enable coverage, and publish the files. The examples use GitHub Actions, but the steps are the same on any CI server.

## 1. Enable Coverage In The Job

Start BoxLang with the profiler on, and turn coverage on for the run. With the BoxLang CLI runner:

```yml
      - name: Run Tests With Coverage
        env:
          BOXLANG_CODEPROFILERENABLED: "true"
        run: |
          ./testbox/bin/run \
            --directory=tests.specs \
            --coverage \
            --coverage-path=./src \
            --coverage-browser-dir=tests/results/coverage/browser \
            --coverage-cobertura-path=tests/results/coverage/cobertura.xml \
            --coverage-lcov-path=tests/results/coverage/lcov.info
```

With a web runner and `testbox run` in CommandBox, set the profiler variable when you start the server, then pass the coverage settings to your `/tests/runner.bxm`, for example by defaulting `url.coverageEnabled` from an environment variable. See [Configuring Code Coverage](../code-coverage/configuring-code-coverage.md) for every option.

```yml
      - name: Start Server
        env:
          BOXLANG_CODEPROFILERENABLED: "true"
        run: box server start serverConfigFile=server-boxlang@1.json

      - name: Run Tests
        run: box testbox run
```

## 2. Publish The Reports As Artifacts

Upload the coverage folder with [actions/upload-artifact](https://github.com/actions/upload-artifact). Anyone can download the zip and open `browser/index.html` without any engine installed.

```yml
      - name: Upload Coverage Reports
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: coverage-report
          path: tests/results/coverage/**/*
```

## 3. Show The Percentage On The Run And The Pull Request

[irongut/CodeCoverageSummary](https://github.com/irongut/CodeCoverageSummary) reads a Cobertura file and writes a Markdown summary with a badge. Add it to the job summary, and post it as a single, updating comment on the pull request with [marocchino/sticky-pull-request-comment](https://github.com/marocchino/sticky-pull-request-comment):

```yml
      - name: Code Coverage Summary
        id: coverage
        uses: irongut/CodeCoverageSummary@v1.3.0
        with:
          filename: tests/results/coverage/cobertura.xml
          format: markdown
          output: both
          badge: true
          indicators: true
          hide_branch_rate: true
          hide_complexity: true
          thresholds: "50 85"

      - name: Add Coverage To The Job Summary
        run: cat code-coverage-results.md >> "$GITHUB_STEP_SUMMARY"

      - name: Comment Coverage On The Pull Request
        if: github.event_name == 'pull_request'
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          header: code-coverage
          path: code-coverage-results.md
```

{% hint style="warning" %}
Pull requests from forks get a read-only token, so the comment step cannot post there. Guard it with `github.event.pull_request.head.repo.full_name == github.repository`, or mark it `continue-on-error: true`. The job summary still works for forks.
{% endhint %}

## Other Ways To Use The Reports

### Codecov And Coveralls

Both read Cobertura and LCOV. With [Codecov](https://github.com/marketplace/actions/codecov), point the upload action at the LCOV file:

```yml
      - name: Upload Coverage To Codecov
        uses: codecov/codecov-action@v5
        with:
          files: tests/results/coverage/lcov.info
          token: ${{ secrets.CODECOV_TOKEN }}
```

### SonarQube And SonarCloud

Write the SonarQube XML with `--coverage-sonarqube-path`, then point your Sonar scan at it with the generic coverage property. The scan itself needs a SonarQube or SonarCloud project and a `SONAR_TOKEN` secret.

```properties
# sonar-project.properties
sonar.coverageReportPaths=tests/results/coverage/sonar.xml
```

### Other Servers

GitLab, Azure DevOps and Jenkins read Cobertura XML. Publish `cobertura.xml` with the coverage feature of your server, and keep the `browser` folder as a build artifact.

## TestBox Does This Too

TestBox's own [test workflow](https://github.com/Ortus-Solutions/TestBox/blob/development/.github/workflows/tests.yml) runs coverage on its BoxLang jobs, uploads the reports as artifacts, adds a summary to the run and comments the percentage on pull requests.
