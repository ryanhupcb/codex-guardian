# Codex Guardian

**Your project has a DNA. Don't let AI kill it.**

Codex Guardian is a Codex plugin that extracts your project's unique identity — its architecture patterns, naming conventions, error handling philosophy, testing strategy, and more — then guards every new change against silent drift.

## The Problem

AI coding tools generate correct code. But "correct" isn't the same as "yours."

Every project has implicit conventions — the way errors are handled, how files are organized, what abstractions are preferred. These patterns form a **project DNA** that makes your codebase feel coherent.

When AI writes code, it defaults to generic best practices. Over time, your project accumulates code that *works* but doesn't feel like *your project*. This is **AI drift** — and it's invisible until it's too late.

```
Before AI:  ████████████████████  100% your DNA
After 50 AI PRs:  ████████████░░░░░░░░  60% your DNA, 40% generic AI patterns
```

## 5 Skills That Work Together

| Skill | What it does | When to use |
|-------|-------------|-------------|
| `/fingerprint` | Scans your codebase, extracts a 10-dimension DNA profile | Once per project |
| `/presets` | Apply a pre-built DNA profile for common project types | New projects, quick start |
| `/guardian` | Checks every PR/change against your DNA, produces a drift score | Every PR |
| `/evolve` | Tracks DNA changes over time, flags AI drift vs intentional evolution | Weekly/monthly |
| `/compat` | Checks which AI tools are most compatible with your project DNA | Choosing AI tools |

### Built-in Presets

Skip the full scan — start with a pre-built DNA profile:

- **Full-Stack Web App** — MVC, feature modules, REST APIs
- **Go Microservice** — Clean architecture, table-driven tests, structured logging
- **Python Data/ML Pipeline** — Pipeline DAG, pytest, experiment tracking
- **Rust Systems Library** — Layered modules, thiserror/anyhow, doc tests
- **React/Next.js Frontend** — Component-based, server/client boundary, error boundaries

### 10 DNA Dimensions

```
Architecture      Error Handling    Naming
Abstraction       Testing           Comments
API Design        Dependencies      Organization
Observability
```

Each dimension is scored: **ALIGNED**, **MINOR DRIFT**, **MAJOR DRIFT**, or **CRITICAL DRIFT**.

## Quick Start

### Install

```bash
# Add to your Codex marketplace
codex plugin marketplace add ryanhu/codex-guardian
```

Or install manually by copying this repo to your plugins directory.

### Use

```bash
# Option A: Full scan (recommended for existing projects)
/fingerprint

# Option B: Quick start with a preset (new projects)
/presets

# Review a PR against your DNA
/guardian

# Track DNA evolution over time
/evolve

# Check which AI tools fit your project best
/compat
```

### Example Output

**Guardian Report** for a PR that adds a new API endpoint:

```
## Drift Summary
| Dimension      | Score         | Issues |
|----------------|---------------|--------|
| Architecture   | ALIGNED       | 0      |
| Error Handling | MAJOR DRIFT   | 2      |
| Naming         | MINOR DRIFT   | 3      |
| Testing        | MAJOR DRIFT   | 1      |
| ...            | ...           | ...    |

Overall Drift Score: 4/10

## Issues Found

### MAJOR
- src/handlers/user.ts:42 — Uses try/catch with raw exceptions.
  This project uses Result<T, E> types for error propagation.
  Fix: wrap in Result and use the project's AppError enum.

- tests/handlers/user.test.ts — Uses mockAll() pattern.
  This project mocks only external boundaries (DB, HTTP).
  Fix: replace unit mocks with a test DB fixture.
```

## How It's Different

| Tool | What it checks | What it misses |
|------|---------------|----------------|
| Linter (ESLint) | Syntax and style rules | Architecture, philosophy, conventions |
| Code Review | Logic bugs and security | Project DNA alignment |
| Codex Security | Vulnerabilities | Naming, testing style, abstraction level |
| **Guardian** | **Your project's identity** | — |

Guardian doesn't replace your linter or security scanner. It catches what they can't: the *character* of your codebase.

## DNA Profile Format

The fingerprint skill generates `PROJECT_DNA.md` at your project root. It covers:

- **Architecture** — monolith, microservice, hexagonal, etc.
- **Error Handling** — fail-fast, graceful, Result types, exceptions
- **Naming** — camelCase, snake_case, domain vocabulary
- **Abstraction** — minimal, moderate, heavy
- **Testing** — unit-heavy, balanced, integration-first
- **Comments** — density, language, why-vs-what philosophy
- **API Design** — REST, GraphQL, RPC patterns
- **Dependencies** — minimal, pragmatic, rich
- **Organization** — by-feature, by-layer, co-location
- **Observability** — structured logs, metrics patterns

## Contributing

Ideas for new DNA dimensions? Better drift detection heuristics? PRs welcome.

```bash
git clone https://github.com/ryanhu/codex-guardian
# Edit skills/<name>/SKILL.md
# Test in Codex by pointing a local marketplace at your clone
```

### Adding a New Skill

1. Create `skills/<your-skill>/SKILL.md`
2. Add frontmatter with `name` and `description`
3. Write the skill instructions
4. Run the CI validation: push to your fork and check GitHub Actions

### Proposing a New DNA Dimension

Open an issue using the "New DNA Dimension" template. Tell us:
- What convention does it track?
- Why would AI code drift in this dimension?
- What code patterns signal alignment vs drift?

## Git Hooks (Optional)

Auto-check for drift indicators on every commit:

```bash
cp hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

The pre-commit hook checks for common AI drift indicators:
- Debug print statements (`console.log`, `print()`, etc.)
- Generic variable names (`data`, `result`, `temp`, etc.)
- Large single-file additions (potential AI dumps)
- Unexplained TODO/FIXME markers

## Examples

See real output in the `examples/` directory:
- [Sample DNA Profile](examples/sample-dna-profile.md) — what a fingerprint looks like
- [Sample Guardian Report](examples/sample-guardian-report.md) — what a drift check produces

## Roadmap

- [ ] DNA diff visualization (terminal-based charts)
- [ ] Multi-language DNA profiles (polyglot projects)
- [ ] Team DNA consensus mode (merge profiles from multiple maintainers)
- [ ] DNA drift alerts via GitHub Actions
- [ ] Integration with popular CI platforms

## License

MIT
