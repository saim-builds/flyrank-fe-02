# FlyRank AI Internship — Front-End AI Engineering (FE-02)

Repository for my **Front-End AI Engineering internship at FlyRank AI**. It currently documents an experiment comparing AI-assisted development workflows.

## What's Inside

### AI-Assisted Development Workflow Comparison — [`WORKFLOW.md`](WORKFLOW.md)

An experiment that builds the same user settings form twice:

1. From a **vague AI prompt**
2. From a **precise prompt** — with requirements, constraints, accessibility guidance and verification instructions

**Findings:**

- The precise-prompt implementation shipped with **5 automated tests, all passing** — covering valid submission, display-name trimming, empty and whitespace-only names, invalid emails, and blocking success feedback on invalid input
- It also added stronger **accessibility**: explicit labels, error messages linked with `aria-describedby`, and live feedback regions
- Reviewing the diff still mattered: the AI also removed `package-lock.json`, `tsconfig.json` and `src/vite-env.d.ts` and changed the entry point — unrelated changes that had to be caught in review

**Takeaway:** precise prompts produce tested, accessible code — but passing tests alone don't prove the app works. Diff review, a build check and UI testing remain essential in AI-assisted development.

## Repository Contents

| Item | Purpose |
|---|---|
| `WORKFLOW.md` | The workflow comparison experiment and its conclusions |
| `.cursor/rules` | Cursor editor rules used during the internship |
| `LICENSE` | MIT License |

## Status

Internship in progress — further frontend tasks will be added here.

## License

MIT — see [LICENSE](LICENSE).
