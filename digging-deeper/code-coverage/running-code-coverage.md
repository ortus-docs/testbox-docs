---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/digging-deeper/introduction/running-code-coverage
---

# Running Code Coverage

{% hint style="info" %}
Code coverage requires BoxLang. On CFML engines the coverage settings are ignored and no coverage report is produced.
{% endhint %}

You need three things: TestBox 7.3 or higher, BoxLang, and the BoxLang code profiler turned on.

## 1. Turn On The Code Profiler

The profiler is off by default because it adds overhead. Turn it on with an environment variable, or in `boxlang.json`, and **restart BoxLang**:

```bash
export BOXLANG_CODEPROFILERENABLED=true
```

```json
{
    "codeProfilerEnabled": true
}
```

{% hint style="warning" %}
If TestBox runs with coverage enabled but the profiler is off, nothing fails and no coverage section appears. If you turned the profiler on after your code was compiled, clear the compiled class cache once so the code is recompiled with profiling: `systemCacheClear( "classfiles" )` and `systemCacheClear( "page" )`.
{% endhint %}

## 2. Enable Coverage

Coverage is opt-in. Pick the runner you use.

### The CLI Runner

Pass `--coverage` to `./run`. **Changed in TestBox 7.3:** the BoxLang CLI runner supports coverage.

```bash
BOXLANG_CODEPROFILERENABLED=true ./testbox/bin/run \
    --directory=tests.specs \
    --coverage \
    --coverage-path=./src \
    --coverage-browser-dir=./tests/results/coverage/browser \
    --coverage-cobertura-path=./tests/results/coverage/cobertura.xml \
    --coverage-lcov-path=./tests/results/coverage/lcov.info
```

The coverage percentage prints at the end of the run. See [Configuring Code Coverage](configuring-code-coverage.md) for every flag.

### The Web Runner

Open your `/tests/runner.bxm` and default `coverageEnabled` to `true`, or pass `?coverageEnabled=true` on the URL:

```markup
<bx:param name="url.coverageEnabled" default="true" type="boolean">
```

Then run the suite from the browser, or with `testbox run` in CommandBox.

### Programmatically

Pass the `coverage` options when you create TestBox:

```java
testbox = new testbox.system.TestBox(
    directory = "tests.specs",
    options   = {
        coverage : {
            enabled       : true,
            pathToCapture : expandPath( "/src" )
        }
    }
)
```

## 3. Read The Results

In the output of your reporter you will see the percentage of executable lines that ran:

```
[Total Coverage: 73.3%]
```

Only executable lines count. Comments, whitespace and markup are not part of the total, and a file with no executable code reports 100%.

Add a [coverage browser](configuring-code-coverage.md#coveragebrowseroutputdir) to see exactly which lines ran, and the [Cobertura, LCOV or SonarQube](configuring-code-coverage.md#coverage-report-files) files to feed your CI.
