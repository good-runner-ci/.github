<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/good-runner-ci/good-runner/main/brand/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/good-runner-ci/good-runner/main/brand/logo-light.svg" alt="good-runner" width="420">
</picture>
</p>

**Run GitHub Actions jobs on your own machines, or on machines other people donate.**

![A small desktop computer sitting idle on a bookshelf between old books, a jar of screws and a lamp](https://raw.githubusercontent.com/good-runner-ci/good-runner/main/brand/banner.png)

**good-runner is pre-release, and you can't use it yet.** The website and the GitHub App aren't set up. The code is being written in the open in [good-runner](https://github.com/good-runner-ci/good-runner).

### How it is meant to work

If you have a machine to spare, you choose the repos it helps and put them in order. It takes their jobs when it's idle. Each job is sandboxed by default, in a throwaway VM that is destroyed when the job ends.

If you maintain a repo, a workflow asks for a donated machine by label:

```yaml
runs-on: good-runner/linux-arm64/${{ github.run_id }}
```

A public repo can accept help from anyone, once its maintainer turns that on. A private repo only gets machines from donors its maintainer has approved by name.

> [!WARNING]
> Whoever owns the machine can read everything the job sees, including its code, token and secrets, and can fake its result. Don't build releases or keep signing keys on donated hardware.

### Read more

- [The specification](https://github.com/good-runner-ci/good-runner/blob/main/docs/spec.md), including what the sandbox does and doesn't protect against
- [The clickable mock](https://github.com/good-runner-ci/good-runner/tree/main/docs/mocks) of the site
- [iyi](https://iyi.dev), the language good-runner is written in

Apache License 2.0.
