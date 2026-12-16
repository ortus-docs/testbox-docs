---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/digging-deeper/introduction/configuring-code-coverage
---

# Configuring Code Coverage

{% hint style="info" %}
Code coverage requires BoxLang with the code profiler enabled. On CFML engines every option on this page is ignored and no coverage report is produced.
{% endhint %}

By default, coverage tracks the code under your `pathToCapture`. For the most accurate numbers, track only your own code. Leave out:

* Third party frameworks such as ColdBox or TestBox itself
* Modules installed by CommandBox (your `/modules` folder)
* Build and backup folders
* Code you are not testing, such as the `/tests` folder

## Default Settings

Coverage is **disabled by default**. Configure it with `<bx:param>` tags in your `/tests/runner.bxm`, placed before the include of the runner. Every setting can also be sent as a URL variable. (A `.cfm` runner uses `<cfparam>` with the same names.)

```markup
<bx:param name="url.coverageEnabled"       default="false" type="boolean">
<bx:param name="url.coveragePathToCapture" default="#expandPath( '/root' )#">
<bx:param name="url.coverageWhitelist"     default="">
<bx:param name="url.coverageBlacklist"     default="/testbox,/coldbox,/tests,/modules,Application.bx,/index.bxm">
<!---<bx:param name="url.coverageBrowserOutputDir"        default="#expandPath( '/tests/results/coverage/browser' )#">--->
<!---<bx:param name="url.coverageSonarQubeXMLOutputPath"  default="#expandPath( '/tests/results/coverage/sonar.xml' )#">--->
<!---<bx:param name="url.coverageCoberturaXMLOutputPath"  default="#expandPath( '/tests/results/coverage/cobertura.xml' )#">--->
<!---<bx:param name="url.coverageLcovOutputPath"          default="#expandPath( '/tests/results/coverage/lcov.info' )#">--->
```

## Options Reference

| Option | Runner URL variable | CLI flag | Default |
| --- | --- | --- | --- |
| `enabled` | `coverageEnabled` | `--coverage` | `false` |
| `pathToCapture` | `coveragePathToCapture` | `--coverage-path` | the `/root` mapping, or the web root. The CLI uses the project root |
| `whitelist` | `coverageWhitelist` | `--coverage-whitelist` | empty (everything) |
| `blacklist` | `coverageBlacklist` | `--coverage-blacklist` | empty |
| `browser.outputDir` | `coverageBrowserOutputDir` | `--coverage-browser-dir` | empty (no browser) |
| `sonarQube.XMLOutputPath` | `coverageSonarQubeXMLOutputPath` | `--coverage-sonarqube-path` | empty |
| `cobertura.XMLOutputPath` | `coverageCoberturaXMLOutputPath` | `--coverage-cobertura-path` | empty |
| `lcov.outputPath` | `coverageLcovOutputPath` | `--coverage-lcov-path` | empty |
| `coverageThresholds` | none | none | `{ good : 85, bad : 50 }` |
| `isBatched` | `isBatched` | none | `false` |

## coverageEnabled

Set to `true` to turn coverage on. It needs the BoxLang code profiler, see [Running Code Coverage](running-code-coverage.md).

{% hint style="warning" %}
**Changed in TestBox 7.1:** this setting defaults to `false`. Coverage is opt-in: set the param to `true`, or pass `?coverageEnabled=true` on the URL.
{% endhint %}

## coveragePathToCapture

The root folder of the code you want coverage for. It must be an absolute path, and CF mappings from your `/tests/Application.bx` are fine. Set it to your source folder rather than the whole web root and filter down from there: capturing less is faster.

```markup
<bx:param name="url.coveragePathToCapture" default="#expandPath( '/src' )#">
```

## coverageWhitelist

A comma-delimited list of file globs, relative to `coveragePathToCapture`. Empty means everything is tracked. As soon as you add one pattern, **only** matching files are tracked.

```markup
<bx:param name="url.coverageWhitelist" default="/handlers/,/models/">
```

Globbing rules:

* `?` matches a single character, like `/Application.b?`
* `*` matches characters within a folder or file name, like `/models/*Service.bx`
* `**` matches across sub folders, like `/models/**.bx`
* `foo` matches any file or folder recursively, `/foo` is locked to the root
* A trailing slash forces a folder match, like `/tests/`

## coverageBlacklist

A comma-delimited list of globs, relative to `coveragePathToCapture`, applied on top of the whitelist to remove files or folders. Use it when it is easier to list a few exceptions than to build a long whitelist.

```markup
<bx:param name="url.coverageBlacklist" default="/testbox/,/build/,/myTest.bx">
```

## coverageBrowserOutputDir

The Code Coverage Browser is a static HTML site that lets you inspect every tracked file and see which lines ran. It needs no engine to view, so you can zip it, email it or store it as a build artifact.

Give it a dedicated absolute folder. **The folder is wiped on every run**, so never point it at a folder that holds anything else.

```markup
<bx:param name="url.coverageBrowserOutputDir" default="#expandPath( '/tests/results/coverage/browser' )#">
```

On Windows, close any Explorer window showing the folder, or the cleanup can fail on a file lock.

## Coverage Report Files

TestBox can write the coverage in three formats that CI tools read. Each takes an absolute file path. **Changed in TestBox 7.3:** the writers create the output folder when it does not exist.

| Format | Option | Read by |
| --- | --- | --- |
| Cobertura XML | `cobertura.XMLOutputPath` | GitHub Actions coverage reporters, Codecov, GitLab, Azure DevOps, Jenkins |
| LCOV | `lcov.outputPath` | Codecov, Coveralls, GitHub Actions LCOV reporters, many IDEs |
| SonarQube generic coverage XML | `sonarQube.XMLOutputPath` | SonarQube and SonarCloud |

```markup
<bx:param name="url.coverageCoberturaXMLOutputPath" default="#expandPath( '/tests/results/coverage/cobertura.xml' )#">
<bx:param name="url.coverageLcovOutputPath"         default="#expandPath( '/tests/results/coverage/lcov.info' )#">
<bx:param name="url.coverageSonarQubeXMLOutputPath" default="#expandPath( '/tests/results/coverage/sonar.xml' )#">
```

{% hint style="warning" %}
**Changed in TestBox 7.3:** the SonarQube XML no longer throws `Key [XMLChildren] can only be use with an Element node, but you have a [DOCUMENT] node here` on BoxLang.
{% endhint %}

See [Code Coverage in CI](../ci/code-coverage-in-ci.md) for how to publish these from a pipeline.

## coverageThresholds

The percentages that color and filter the reports: at or above `good` is green, at or below `bad` is red, in between is amber. The ring, bars, chips and level filters in the Code Coverage Browser and the HTML reporters all follow them. Pass it in the `coverage` options struct.

```java
coverage : { enabled : true, coverageThresholds : { good : 90, bad : 60 } }
```

{% hint style="warning" %}
**Changed in TestBox 7.3:** the option is spelled `coverageThresholds`. The old, misspelled `coverageTresholds` key still works.
{% endhint %}

## isBatched

For large suites you split over several runs, set `isBatched` to merge the coverage from each run into one report.

```markup
<bx:param name="url.isBatched" default="true" type="boolean">
```
