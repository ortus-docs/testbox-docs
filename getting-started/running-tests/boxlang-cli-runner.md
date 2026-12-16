---
description: Run your tests directly with BoxLang in the CLI.
icon: boxing-glove
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/getting-started/running-tests/boxlang-cli-runner
---

# BoxLang CLI Runner

TestBox ships with a BoxLang CLI runner for Linux/Mac and Windows. Run your entire test suite — or individual bundles — directly from the terminal with rich, colored output, real-time streaming, dry runs, and detailed performance analysis.

<figure><img src="../../.gitbook/assets/testbox-boxlang-reporter.png" alt="BoxLang CLI Runner output"><figcaption></figcaption></figure>

{% hint style="danger" %}
The BoxLang CLI runner is a BoxLang-only feature. It runs tests in the BoxLang OS runtime, not inside a web server.
{% endhint %}

BoxLang allows you to build web applications, CLI, serverless, Android, and more. You can use this runner to test each environment. However, please note that if you will be testing web apps from the CLI, you will need to install the web support module into the OS runtime.

### Web Server Testing

If you want to test your web application from the CLI without a running web server, install the `bx-web-support` module into the BoxLang OS runtime. This adds web BIFs, components, and a mock HTTP server so you can do full life-cycle testing purely from the CLI.

```bash
install-bx-module bx-web-support
```

{% hint style="success" %}
If you are building exclusively a web application, we suggest you use the [CommandBox runner](commandbox-runner.md) which calls your runner via HTTP, or the [TestBox RUN IDE](testbox-run-ide.md) for a browser-based experience.
{% endhint %}

### Application.bx Auto-Load

The BoxLang runner **automatically attempts to load your `Application.bx` mappings** from the project root before running any specs. This means custom path mappings, datasources, and settings defined in `Application.bx` are available to your tests without any extra configuration — bringing the CLI experience much closer to a full web server environment.

### Script Locations

The runner scripts live in `testbox/` inside your TestBox installation:

* `run` — Linux / macOS
* `run.bat` — Windows

The runner must be executed from the **root** of your BoxLang project.

### Examples

#### Mac/Linux

```bash
./testbox/run
./testbox/run my.bundle
./testbox/run --directory=tests.specs
./testbox/run --bundles=my.bundle
```

#### Windows

```bash
./testbox/run.bat
./testbox/run.bat my.bundle
./testbox/run.bat --directory=tests.specs
./testbox/run.bat --bundles=my.bundle
```

---

## Execution Options

| Option | Description | Default |
|--------|-------------|---------|
| `--bundles` | Dot-notation list of test bundles to run. Mutually exclusive with `--directory`. | `*` |
| `--bundles-pattern` | Glob pattern for discovering bundles. | `*Spec*.cfc\|*Test*.cfc\|*Spec*.bx\|*Test*.bx` |
| `--directory` | Dot-notation directory to scan for tests. Mutually exclusive with `--bundles`. | `tests.specs` |
| `--recurse` | Recurse into sub-directories. | `true` |
| `--eager-failure` | Stop the run on the first failure. | `false` |
| `--verbose` | Show all spec results as they run. | `false` |

---

## 🌊 Streaming (Real-Time Output)

The `--stream` flag activates real-time output, pushing each spec result to the terminal as it completes rather than buffering until the suite finishes.

<figure><img src="../../.gitbook/assets/testbox-boxlang-stream.gif" alt="BoxLang CLI streaming output"><figcaption></figcaption></figure>

```bash
./testbox/run --stream
./testbox/run --directory=tests.specs --stream
```

<figure><img src="../../.gitbook/assets/testbox-boxlang-stream-options.gif" alt="BoxLang CLI stream with options"><figcaption></figcaption></figure>

{% hint style="info" %}
Streaming is especially useful in CI environments where you need live progress rather than waiting for the full suite to finish before seeing any output.
{% endhint %}

---

## 🔍 Dry Run & Spec Discovery

The `--dry-run` flag discovers and reports every spec that **would** be executed — without actually running any spec closures. Use it to audit coverage, validate label filters, and build test inventories before committing to a full run.

<figure><img src="../../.gitbook/assets/testbox-boxlang-dryrun.gif" alt="BoxLang CLI dry run output"><figcaption></figcaption></figure>

```bash
# Formatted text output
./testbox/run --dry-run

# Raw JSON output — ideal for CI tools and external scripts
./testbox/run --dry-run=json
./testbox/run --dry-run=json --bundles=tests.specs.MySpec | jq .
```

The output lists every suite and spec that would be executed, along with their labels and any skip reasons.

{% hint style="success" %}
Dry run respects **all** the same filtering options as a normal run: `--labels`, `--bundles`, `--directory`, `--filter-suites`, `--filter-specs`, etc.
{% endhint %}

For programmatic dry runs from BoxLang code, see [Dry Run & Spec Discovery](../../digging-deeper/dry-run.md).

---

## 🎯 Output & Focus Options (New in 7.0)

### `--show-failed-only`

Focus your terminal output exclusively on failures and errors, hiding all passing and skipped specs:

```bash
./testbox/run --show-failed-only
```

### `--show-passed` / `--show-skipped`

Fine-grained control over which result types appear in the output:

```bash
./testbox/run --show-passed=false    # hide passing specs
./testbox/run --show-skipped=false   # hide skipped specs
```

### `--stacktrace`

Control how much stack trace detail is shown for failures and exceptions:

```bash
./testbox/run --stacktrace=short   # default — condensed first frame only
./testbox/run --stacktrace=full    # complete Java/BoxLang stack trace
```

### `--max-failures`

Abort the run after a set number of failures — useful for keeping CI output manageable:

```bash
./testbox/run --max-failures=10
```

### Performance Analysis: `--slow-threshold-ms` & `--top-slowest`

Identify slow specs and surface them at the end of the run:

```bash
# Flag any spec taking longer than 500 ms as slow
./testbox/run --slow-threshold-ms=500

# Print a summary of the 5 slowest specs after the run
./testbox/run --top-slowest=5
```

### Combining Output Options

```bash
./testbox/run --show-failed-only --stacktrace=short --max-failures=5 --top-slowest=3
```

---

## Reporting Options

| Option | Description | Default |
|--------|-------------|---------|
| `--reporter` | The reporter to use. Use `agent` for compact JSON built for AI agents, see [Reporters](../../digging-deeper/reporters/README.md#agentreporter---token-efficient-output-for-ai-agents). | `text` |
| `--reportpath` | Directory for report files. | `/tests/results` |
| `--properties-summary` | Generate a `.properties` summary file. | `true` |
| `--properties-filename` | Name for the properties file. | `TEST.properties` |
| `--write-report` | Write the report to a file. | `true` |
| `--write-json-report` | Write a JSON report alongside the main report. | `false` |
| `--write-visualizer` | Write the test visualizer to the report directory. | `false` |

---

## Code Coverage

On BoxLang the runner can report which lines of your code your tests ran. Start the run with the code profiler on, or nothing is captured:

```bash
BOXLANG_CODEPROFILERENABLED=true ./run --coverage \
    --coverage-cobertura-path=$PWD/tests/results/coverage/cobertura.xml \
    --coverage-lcov-path=$PWD/tests/results/coverage/lcov.info \
    --coverage-browser-dir=$PWD/tests/results/coverage/browser
```

| Option | Description | Default |
|--------|-------------|---------|
| `--coverage` | Enable code coverage. | `false` |
| `--coverage-path` | The folder to capture coverage for. | project root |
| `--coverage-whitelist` | Globs, relative to the coverage path, to include. | all |
| `--coverage-blacklist` | Globs, relative to the coverage path, to exclude. | none |
| `--coverage-browser-dir` | Folder for the Code Coverage Browser. It is wiped on every run. | none |
| `--coverage-sonarqube-path` | File for the SonarQube XML. | none |
| `--coverage-cobertura-path` | File for the Cobertura XML. | none |
| `--coverage-lcov-path` | File for the LCOV file. | none |

Use absolute paths for the output options. The console reporter prints the total at the end. See [Code Coverage](../../digging-deeper/code-coverage/README.md) for the browser and the [export formats](../../digging-deeper/code-coverage/README.md#export-formats), and [Code Coverage in CI](../../digging-deeper/ci/code-coverage-in-ci.md) to publish them from your pipeline.

---

## Retries, Failed Specs and Web Servers

<figure><img src="../../.gitbook/assets/testbox-web-server.gif" alt="The BoxLang runner starting a MiniServer, running a browser spec and stopping the server"><figcaption><p>The BoxLang runner starting and stopping your web server</p></figcaption></figure>

These options shine for [browser tests](../../browser-testing/README.md), but `--retries` and `--failed` work for every bundle, `.bx` or `.cfc`.

| Option | Description | Default |
|--------|-------------|---------|
| `--retries` | How many extra times to run a failing or erroring spec. A spec `retries` argument and a bundle `retries` annotation take precedence. Skipped specs are never retried. | `0` |
| `--failed` | Run only the bundles and specs that failed or errored in the last run, read from `{reportpath}/.testbox-failed.json`. Every run writes that file. When it is missing or lists nothing, a message is printed and nothing runs. | `false` |
| `--web-server` | A shell command that starts a web server before the tests run, stopped with its child processes after the tests. Runs with `sh -c` (`cmd /c` on Windows) from the current directory. | |
| `--web-server-url` | The URL polled until the web server answers with a status below 500. Also the default `baseURL` of browser bundles. | `http://localhost:8080` |
| `--web-server-timeout` | How long to wait for the web server to answer, in seconds. When it does not answer in time, the runner stops it, prints the reason and exits with code `1`. | `60` |

```bash
# Start the app, run the browser specs, retry flaky ones once
./testbox/run --directory=tests.browser --web-server="boxlang-miniserver --port 8080" --retries=1

# Rerun only what failed last time
./testbox/run --failed
```

{% hint style="info" %}
Quote a `--web-server` command that contains spaces. When a launcher splits it at its spaces anyway, the runner joins the words after `--web-server=` back together until the next runner option, so a command whose own flags share a runner option name (such as `--directory`) belongs in a script. See [Running Browser Tests](../../browser-testing/running-browser-tests.md) for the details and a CI example.
{% endhint %}

---

## Runner Options

Pass arbitrary options directly through to the selected runner:

```bash
--runner-{option}=value
```

---

## Filtering Options

| Option | Description |
|--------|-------------|
| `--labels` | Only run specs/suites with these labels. |
| `--excludes` | Skip specs/suites with these labels. |
| `--filter-bundles` | Limit execution to these bundle names. |
| `--filter-suites` | Limit execution to these suite names. Direct name matching is supported at any nesting depth. |
| `--filter-specs` | Limit execution to these spec names. |

{% hint style="info" %}
Suite filtering (`--filter-suites`) performs **direct name matching** at any nesting depth — if a suite's name exactly matches the filter value it will always be included regardless of how deeply it is nested.
{% endhint %}
