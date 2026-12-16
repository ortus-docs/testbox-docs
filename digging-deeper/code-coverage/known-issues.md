---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/06sPF32m7jrKRFAXmFkA/digging-deeper/introduction/known-issues
---

# Known Behaviors

## I turned coverage on and there is no coverage section

TestBox only reports coverage when BoxLang's code profiler is on. If it is off, nothing fails and no coverage section appears. Set `BOXLANG_CODEPROFILERENABLED=true` (or `codeProfilerEnabled` in `boxlang.json`) and restart BoxLang. On CFML engines coverage is not available and the settings are ignored.

## Coverage is 0% for code I know ran

The profiler only counts code that was compiled while it was on. If the code was compiled earlier, for example by a previous run without the profiler, clear the compiled caches once and run again:

```java
systemCacheClear( "classfiles" )
systemCacheClear( "page" )
```

## Files with no executable code show 100%

A file that holds only comments, whitespace or markup has no executable lines. TestBox reports it as 100% instead of 0%, and it adds nothing to your total.

## Why didn't this closing brace get tracked?

You may see a closing brace or end tag that looks wrong in the Code Coverage Browser. BoxLang maps each line to the code it compiled, and a brace on a line of its own is usually grouped with a neighbor. It has no effect on your totals, and it goes away once every executable line in the file runs.

## The browser report folder disappeared

The `coverageBrowserOutputDir` folder is deleted and recreated on every run. Use a dedicated folder.
