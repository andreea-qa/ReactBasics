# ReactBasics

A hands-on learning app where you learn every essential React concept step by step, building the app together with an AI agent.

## Who is this for?

Beginner QA automation engineers who already know another programming language (e.g. C#) but have no experience with JavaScript, TypeScript or React.

## How it works

The agent does **not** generate the app for you. For each concept it will:

1. Explain it briefly, with a C# analogy.
2. Show a minimal example.
3. Give you an exercise – you write the code (hints first, solution later).
4. Apply the concept in the app with you.
5. Review your code and ask a few comprehension questions.
6. Summarize the new terms before moving on.

## Tech stack

- [Vite](https://vite.dev/) + [React](https://react.dev/) + TypeScript
- Vitest + React Testing Library
- ESLint (+ Prettier)

## Prerequisites

- Node.js (current LTS)
- VS Code (recommended)
- An AI coding assistant (Claude Code or GitHub Copilot)

## Getting started

The project is scaffolded during the first lessons, so there is nothing to install yet. Commands (install, dev, build, test, lint) will be added here after the tooling lesson.

## Curriculum

- [ ] 1. JavaScript/TypeScript essentials for C# developers
- [ ] 2. Tooling: Node, npm, Vite
- [ ] 3. JSX
- [ ] 4. Components
- [ ] 5. Props and children
- [ ] 6. Conditional rendering
- [ ] 7. Lists and keys
- [ ] 8. Events
- [ ] 9. State (`useState`)
- [ ] 10. Controlled forms
- [ ] 11. Lifting state up
- [ ] 12. `useEffect` and lifecycle
- [ ] 13. Data fetching
- [ ] 14. `useRef`
- [ ] 15. `useContext`
- [ ] 16. `useReducer`
- [ ] 17. Custom hooks
- [ ] 18. Performance (`memo`, `useMemo`, `useCallback`)
- [ ] 19. Routing (React Router)
- [ ] 20. Testing (Vitest, React Testing Library)
- [ ] 21. Project structure and best practices
- [ ] 22. Final mini-project

## Working with the agent

Example prompts:

- "Let's start with lesson 1."
- "Explain `useState` with a C# analogy, but don't give me the solution yet."
- "I wrote this component – please review it."
- "I'm stuck, give me a hint."

## Project documents

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | All conventions and the teaching protocol for AI agents |
| [CLAUDE.md](CLAUDE.md) | Pointer to AGENTS.md (Claude Code) |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Pointer to AGENTS.md (GitHub Copilot) |
| [docs/requirements.md](docs/requirements.md) | Requirements (in Romanian) |

## Progress

Tick the curriculum checklist above as you complete each concept.
