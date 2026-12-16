---
description: >-
  TestBox is a next-generation testing framework based on BDD (Behavior Driven
  Development) and TDD (Test Driven Development), providing a clean, obvious
  syntax for writing tests.
icon: house-chimney-user
metaLinks:
  alternates:
    - https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/
---

# Introduction

![alt text](.gitbook/assets/testbox-logo-full-dark-M.png)

**TestBox** is a modern testing framework for [BoxLang](https://www.boxlang.io) and ColdFusion (CFML), built around [behavior-driven development (BDD)](http://en.wikipedia.org/wiki/Behavior-driven_development) and designed to make tests clear and expressive. It includes BDD and xUnit testing, console and web runners, assertion and expectation libraries, and MockBox for mocking and stubbing.

{% tabs %}
{% tab title="BDD - BoxLang" %}
```java
class{

  function run(){
  	describe( "My calculator features", () => {

		beforeEach( () => {
			variables.calc = new Calculator()
		} )

		// Using expectations library
		it( "can add", () => {
			expect( calc.add(1,1) ).toBe( 2 )
		} )

		// Using assert library
		test( "it can multiply", () => {
			assertIsEqual( calc.multiply(2,2), 4 )
		} )
	} )
  }

}
```
{% endtab %}

{% tab title="xUnit - BoxLang" %}
```groovy
/**
 * My calculator features
 */
class{

	property calc;

	function setup(){
	    calc = new Calculator()
	}

	// Function name includes the word 'test'
	// Using expectations library
	function testAdd(){
	    expect( calc.add(1,1) ).toBe( 2 )
	}

	// Any name, but with a test annotation
	// Using assertions library
	@test
	function itCanMultiply(){
	    $assert.isEqual( calc.multiply(2,2), 4 )
	}
}
```
{% endtab %}

{% tab title="BDD - CFML" %}
```cfscript
component{

  function run(){
  	describe( "My calculator features", () => {

		beforeEach( () => {
			variables.calc = new Calculator()
		} );

		// Using expectations library
		it( "can add", () => {
			expect( calc.add(1,1) ).toBe( 2 )
		} );

		// Using assert library
		test( "it can multiply", () => {
			$assert.isEqual( calc.multiply(2,2), 4 )
		} );
	} );
  }

}
```
{% endtab %}

{% tab title="xUnit - CFML" %}
```cfscript
/**
 * My calculator features
 */
component{

	property calc;

	function setup(){
	    calc = new Calculator()
	}

	// Function name includes the word 'test'
	// Using expectations library
	function testAdd(){
	    expect( calc.add(1,1) ).toBe( 2 )
	}

	// Any name, but with a test annotation
	// Using assertions library
	function itCanMultiply() test{
	    $assert.isEqual( calc.multiply(2,2), 4 )
	}
}
```
{% endtab %}
{% endtabs %}

<figure><img src=".gitbook/assets/testbox-suite-run.gif" alt=""><figcaption><p>Runner</p></figcaption></figure>

## Browser Testing

Drive a real browser (Chromium, Firefox or WebKit) right from your specs. Add the `@browser` annotation to a spec, call `browse()`, and assert on what your users actually see. Powered by [bx-playwright](https://bxplaywright.boxlang.io) on BoxLang.

{% hint style="info" %}
Browser testing requires BoxLang and the bx-playwright module. Write browser specs as BoxLang classes (`.bx`) and keep them out of Lucee and Adobe runs. On BoxLang without bx-playwright they skip with an install hint, so the rest of your suite still runs.
{% endhint %}

<figure><img src=".gitbook/assets/browser-testing-demo.gif" alt="A browser spec signing in to a demo shop and checking the dashboard"><figcaption><p>A browser spec signing in and checking the dashboard</p></figcaption></figure>

{% code title="tests/specs/browser/ShopSpec.bx" %}
```java
@baseURL( "http://localhost:8090" )
@browserProfile( "ci" )
class extends="testbox.system.BaseSpec" {

	function run() {
		describe( "Ortus Shop", () => {
			it( "signs in and shows the dashboard", () => {
				browse( ( page ) => {
					page.visit( "/" )
						.fill( "Email", "luis@ortus.com" )
						.fill( "Password", "secret" )
						.click( "Sign in" )
					expect( page ).toHavePath( "/dashboard.html" )
					expect( page ).toSee( "Welcome, Luis" )
				} )
			} )
		} )
	}

}
```
{% endcode %}

When a browser spec fails, TestBox captures the evidence for you: a **screenshot** of the page, a Playwright **trace** you can step through, and a **video** of the run, all linked right on the failing spec in your report.

<figure><img src=".gitbook/assets/browser-testing-report-attachments.png" alt="A failing browser spec in the HTML report with its screenshot, trace and video attached"><figcaption><p>Failure screenshot, trace and video attached to the failing spec</p></figcaption></figure>

<figure><img src=".gitbook/assets/browser-testing-trace-viewer.png" alt="The Playwright trace viewer showing the failed assertion"><figcaption><p>Step through the failure in the Playwright trace viewer</p></figcaption></figure>

Then fix it and rerun only what failed with `--failed` or the **Run Failed** button. Start with the [Browser Testing guide](browser-testing/README.md).

### Features At A Glance

Here is a simple listing of features TestBox brings to the table:

* BDD style or xUnit style testing
* Testing life-cycle methods
* [MockBox](http://wiki.coldbox.org/wiki/MockBox.cfm) integration for mocking and stubbing
* Mocking data library for mocking JSON/complex data and relationships
* Ability to extend and create custom test runners and reporters
* Extensible reporters, bundled with tons of them:
  * JSON
  * XML
  * JUnit XML
  * Text
  * Console
  * TAP ([Test Anything Protocol](http://testanything.org/))
  * Simple HTML
  * Min - Minimalistic Heaven
  * Raw
  * CommandBox
* [Browser testing](browser-testing/README.md) with automatic failure screenshots, traces and videos
* Rerun only what failed, from the CLI (`--failed`) or the web runners (**Run Failed**)
* Asynchronous testing
* Multi-suite capabilities
* Test skipping
* Test labels and tagging
* Testing debug output stream
* [Code Coverage](digging-deeper/code-coverage/README.md) on BoxLang with the built-in code profiler: a [coverage browser](digging-deeper/code-coverage/README.md), Cobertura, LCOV and SonarQube [exports](digging-deeper/code-coverage/README.md#export-formats) and [CI reports](digging-deeper/ci/code-coverage-in-ci.md)
* Much more!

## Code Coverage

See which lines of your code your tests actually run. TestBox reads BoxLang's built-in code profiler, so there is nothing to install and no license to buy.

{% hint style="info" %}
Code coverage requires BoxLang. On CFML engines the coverage settings are ignored and no report is produced.
{% endhint %}

```bash
BOXLANG_CODEPROFILERENABLED=true ./run --coverage
```

<figure><img src=".gitbook/assets/code-coverage-demo.gif" alt="Browsing a coverage report: filter, fold folders, open a file and jump between missed lines"><figcaption><p>The Code Coverage Browser</p></figcaption></figure>

* A **coverage card** in the HTML reporters and the total in your console output
* A self-contained **coverage browser** with folder roll-ups, filters, hit counts and a jump to the next missed line
* **Cobertura**, **LCOV** and **SonarQube** [exports](digging-deeper/code-coverage/README.md#export-formats) for the tools you already use
* [Code Coverage in CI](digging-deeper/ci/code-coverage-in-ci.md): a coverage comment on every pull request, a run summary and the full report as an artifact

Start with [Code Coverage](digging-deeper/code-coverage/README.md).

## Versioning

TestBox is maintained under the [Semantic Versioning](https://semver.org) guidelines as much as possible. Releases will be numbered in the following format:

```
<major>.<minor>.<patch>
```

And constructed with the following guidelines:

* bumpBreaking backward compatibility bumps the major (and resets the minor and patch)
* New additions without breaking backward compatibility bump the minor (and resets the patch)
* Bug fixes and misc changes bump the patch

## License

TestBox is open source and licensed under the [Apache 2](https://www.apache.org/licenses/LICENSE-2.0.html) License. If you use it, please try to mention it in your code or website.

* Copyright by Ortus Solutions, Corp
* TestBox is a registered trademark by Ortus Solutions, Corp

{% hint style="info" %}
The ColdBox Websites, Documentation, logo, and content have a separate license, and they are separate entities.
{% endhint %}

## Discussion & Help

* Help Group: [https://community.ortussolutions.com/c/communities/testbox/11](https://community.ortussolutions.com/c/communities/testbox/11)
* BoxTeam Slack : [https://boxteam.ortussolutions.com](https://boxteam.ortussolutions.com)

## Reporting a Bug

We all make mistakes from time to time :) So why not let us know about it and help us out? We also love pull requests, so please star us and fork us: [https://github.com/Ortus-Solutions/TestBox](https://github.com/Ortus-Solutions/TestBox)

* By Jira: [https://ortussolutions.atlassian.net/browse/TESTBOX](https://ortussolutions.atlassian.net/browse/TESTBOX)

## Professional Open Source

![Ortus Solutions, Corp](<.gitbook/assets/ortussolutions_button (1).png>)

TestBox is a professional open source software backed by [Ortus Solutions, Corp](https://www.ortussolutions.com/products/testbox) offering services like:

* Custom Development
* Professional Support & Mentoring
* Training
* Server Tuning
* Security Hardening
* Code Reviews
* [Much More](https://www.ortussolutions.com/services)

## Resources

* Official Site: [https://www.ortussolutions.com/products/testbox](http://www.ortussolutions.com/products/testbox)
* Current API Docs: [https://apidocs.ortussolutions.com/testbox/current](https://apidocs.ortussolutions.com/testbox/current)
* Help Group: [https://community.ortussolutions.com/c/communities/testbox/11](https://community.ortussolutions.com/c/communities/testbox/11)
* Source Code: [https://github.com/Ortus-Solutions/TestBox](https://github.com/Ortus-Solutions/TestBox)
* Bug Tracker: [https://ortussolutions.atlassian.net/browse/TESTBOX](https://ortussolutions.atlassian.net/browse/TESTBOX)
* Twitter: [@ortussolutions](http://www.twitter.com/ortussolutions)
* Facebook: [https://www.facebook.com/ortussolutions](https://www.facebook.com/ortussolutions)

#### HONOR GOES TO GOD ABOVE ALL

Because of His grace, this project exists. If you don't like this, don't read it, it's not for you.

> Therefore being justified by **faith**, we have peace with God through our Lord Jesus Christ: By whom also we have access by **faith** into this **grace** wherein we stand, and rejoice in hope of the glory of God. - Romans 5:5
