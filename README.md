# skills

Reusable agent skills for use with [incus-spawn (`isx`)](https://github.com/Sanne/incus-spawn) templates and coding agents.

## Available skills

- `codebase-audit` — Structured efficiency, reliability, concurrency, and build/runtime audit executed in two phases (correctness & clear wins first, benchmark-driven trade-offs second).
- `openjdk-configure` — Configure and build OpenJDK in `~/jdk` (or another JDK checkout) — release or fastdebug, wiring in `jtreg`, `gtest`, `jmh`, Capstone, and `ccache`.
- `openjdk-test` — Run OpenJDK tests (`tier1`, `jtreg`, HotSpot `gtest`), in-tree JMH microbenchmarks (`micro:`), and Capstone JIT disassembly (`-XX:+PrintAssembly`).
- `openjdk-contribute` — Prepare an OpenJDK contribution with Skara (`git jcheck`, `git webrev`, `git pr`, `git defpath`, `git sync`).

## Using in an `isx` template

Unpinned:

```yaml
skills:
  - Sanne/skills@codebase-audit
```

Or with a catalog `repo:` and `list:`:

```yaml
skills:
  repo: Sanne/skills
  list:
    - codebase-audit
```

Pinned to a tag and commit:

```yaml
skills:
  repo: Sanne/skills
  ref: v1
  commit: <commit-sha>
  path: skills
  list:
    - codebase-audit
```
