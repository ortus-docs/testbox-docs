---
icon: spinner
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/digging-deeper/introduction-1
---

# Continous Integration

![](../../.gitbook/assets/The-Existing-Challenges-of-Continuous-Integration-CI.png)

[Continuous Integration](https://en.wikipedia.org/wiki/Continuous_integration) (CI) is a development process that requires developers to **integrate** their code into a shared source code repository (git,svn,mercurial,etc) several times a day, while a monitoring process detects code commits and acts upon those commits. Those actions can be the actual checkout of branches, execution of build processes, quality control, and of course our favorite; automated testing.

TestBox can integrate with all major CI servers as all you need to do is be able to execute your test suites and produce reports. You can see that in our [Running Tests](../../getting-started/running-tests/) section and [Reporters](../reporters/).

## Benefits of Continuous Integration

* Decrease the feedback loop
* Discover defects faster before production releases
* Developer Accountability
* Increase code visibility and promote communication
* Increase quality control
* Reduce integration issues with other features
* Develop in an Agile/Scrum fashion with continuous improvement
* Much More...

## Code Coverage

CI is the best place to track how much of your code your tests run. See [Code Coverage in CI](code-coverage-in-ci.md) to publish coverage reports and show the percentage on every pull request.

## CI Servers

Here is a listing of some of the major CI servers:

* Jenkins - [https://jenkins.io/](https://jenkins.io/)
* Gitlab - [https://gitlab.com/](https://gitlab.com/)
* Travis - [https://travis-ci.org/](https://travis-ci.org/)
* Bamboo - [https://www.atlassian.com/software/bamboo](https://www.atlassian.com/software/bamboo)
* TeamCity - [https://www.jetbrains.com/teamcity/](https://www.jetbrains.com/teamcity/)
