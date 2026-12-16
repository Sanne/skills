# skills

Reusable agent skills for use with [incus-spawn (`isx`)](https://github.com/Sanne/incus-spawn) templates and coding agents.

## Available skills

- `codebase-audit` — Structured efficiency, reliability, concurrency, and build/runtime audit executed in two phases (correctness & clear wins first, benchmark-driven trade-offs second).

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
