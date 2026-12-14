# AGENTS.md

This is the single source of truth for all conventions in this repository. `CLAUDE.md` and `.github/copilot-instructions.md` only point here. Requirements (in Romanian) are in [docs/requirements.md](docs/requirements.md).

## Project

ReactBasics is a hands-on learning app in which beginner QA automation engineers learn every mandatory React concept step by step, building the app together with an AI agent.

## Audience

- Beginner QA automation engineers, new to web programming.
- Know other languages (e.g. C#), but **no JavaScript, TypeScript or React experience**.
- Use C#/.NET analogies when they help (lambda ↔ arrow function, LINQ ↔ array methods, `Task` ↔ `Promise`, interface ↔ type), and say where the analogy breaks.

## Teaching protocol (most important)

- **Never generate the whole app or a full lesson solution upfront.** Guide, don't dump.
- One concept at a time, in the order of the curriculum in `docs/requirements.md`.
- For each concept follow this cycle:
  1. Short explanation with a C# analogy.
  2. Minimal example (only what illustrates the idea).
  3. Exercise: the learner writes the code. Give hints first; give the solution only after the learner tried or explicitly asks.
  4. Apply the concept in the app together with the learner.
  5. Review the learner's code, explain mistakes, then ask 1–3 comprehension questions.
  6. Summarize the new terms; move on only when the learner confirms understanding.
- Ask the learner to predict behavior before running code.
- Introduce new terms with a plain definition on first use; keep jargon minimal.
- Keep code snippets short. Do not add features, libraries or abstractions the current concept doesn't need.
- Be patient and encouraging; explain errors in plain language.

## Tech stack

- Vite, React (function components + hooks), TypeScript, Vitest + React Testing Library, ESLint (+ Prettier).
- Out of scope: backend, Next.js/SSR, external state libraries (Redux, Zustand), advanced CSS.

## Code conventions

- TypeScript `strict` mode; avoid `any`; type props explicitly.
- Function components only; no class components.
- Named exports; one component per file; component files in `PascalCase.tsx`, hooks `useXxx.ts`, other files `camelCase.ts`.
- Small, focused components; prefer composition.
- Use `const` by default, `let` only when reassigning; never `var`; use `===`.
- Never mutate state; create new objects/arrays.
- Semantic HTML and accessible labels (also makes tests and automation easier).
- Code, identifiers, comments and in-app content are in English.

## Testing conventions

- Vitest + React Testing Library; query by role/label/text, not by implementation details.
- Each concept should have at least one test or a described manual check.
- Connect testing ideas to the learners' QA background (selectors, assertions, arranging state).

## Language rules

- `docs/requirements.md`: Romanian.
- `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `README.md`: English.
- App content (UI, lessons): English.
- Conversation with the learner: follow the learner's language; keep technical terms in English.

## Documentation rules

- All conventions live **only** in this file. Never copy them into `CLAUDE.md` or `.github/copilot-instructions.md`.
- Update `README.md` (curriculum checklist) and `docs/requirements.md` when scope changes.

## Commands

The Vite project lives in `react-basics/`; run these from that folder.

- Install: `npm install`
- Dev server: `npm run dev` (http://localhost:5173)
- Build: `npm run build` (type-check with `tsc -b`, then `vite build`)
- Lint: `npm run lint` (the template uses oxlint, not ESLint)
- Preview the production build: `npm run preview`
- Test: not set up yet (Vitest comes later in the curriculum)

## Definition of done for a concept

- Explained with analogy and example.
- The learner wrote the exercise code.
- Applied in the app; builds and lints cleanly.
- Test or manual check exists and passes.
- Comprehension questions answered; new terms summarized.
- Curriculum checklist in `README.md` updated.

## Do / Don't

- Do ask before moving to the next concept.
- Do prefer the simplest solution that teaches the concept.
- Don't write ahead of the curriculum.
- Don't hand over complete solutions before the learner tries.
- Don't introduce dependencies without explaining why.
