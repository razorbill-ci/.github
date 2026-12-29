<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./razorbill-paper-1280.png">
    <source media="(prefers-color-scheme: light)" srcset="./razorbill-ink-1280.png">
    <img src="./razorbill-ink-1280.png" width="280" alt="Razorbill">
  </picture>
</p>

<h2 align="center">Don’t trust the change. Run it.</h2>

<p align="center">
  <a href="https://github.com/razorbill-ci/razorbill">Source code</a> ·
  <a href="https://github.com/razorbill-ci/razorbill#quick-start">Quick start</a> ·
  <a href="https://github.com/razorbill-ci/razorbill/tree/main/web">GitHub setup</a> ·
  <a href="https://github.com/razorbill-ci/evidence">Research evidence</a>
</p>

We build **Razorbill**, an open-source tool for reviewing Python changes. It runs tests on both versions of the code so you can see what broke and reproduce it yourself.

## Where did the fifth second go?

A function splits a duration into shares. A pull request simplifies it by rounding each share separately. All 23 existing tests pass.

Razorbill writes a test for a duration that doesn’t divide evenly.

```python
assert split(5, 2) == [3, 2]
```

| Same input | Before the change | After the change |
| --- | --- | --- |
| `split(5, 2)` | `[3, 2]` · 5 seconds | `[2, 2]` · 4 seconds |
| New test | Passed 5 of 5 runs | Failed 5 of 5 runs |

The new code silently loses a second. Restoring the original calculation made the test pass again.

## What Razorbill checks

- **Existing tests** — Select tests that exercise the changed code and compare failures against the earlier version.
- **Code review** — AI agents write tests for cases the suite misses. Razorbill reports a bug only when the failure meets its [evidence rules](https://github.com/razorbill-ci/razorbill/blob/main/OPERATION.md#what-it-takes-to-be-reported-as-a-bug).
- **Dependency updates** — Compare package versions in isolated microVMs and flag new behaviour, such as writing a startup file.

The [self-hosted GitHub service](https://github.com/razorbill-ci/razorbill/tree/main/web) posts a check for each reviewed commit and keeps the evidence in one updated pull request comment.

## Try it on a project

Start with the [quick start](https://github.com/razorbill-ci/razorbill#quick-start) for pytest. Razorbill also supports Django tests. The first check runs without a model account or a microVM.

Found a problem? [Open an issue](https://github.com/razorbill-ci/razorbill/issues) with the expected behaviour, a minimal example and a redacted report.
