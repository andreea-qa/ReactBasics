# Cerințe – ReactBasics

## 1. Scop

ReactBasics este o aplicație de învățare prin practică, construită **împreună** cu un agent AI, prin care cursanții parcurg pas cu pas toți termenii și conceptele obligatorii pentru a cunoaște React și a putea construi aplicații React.

## 2. Public țintă

- QA automation începători în programarea web.
- Cunosc alte limbaje de programare (de ex. C#), dar **nu au experiență cu JavaScript, TypeScript sau React**.
- Explicațiile trebuie să folosească analogii cu C# / .NET acolo unde ajută (ex. `let/const` vs `var`, lambda vs arrow function, LINQ vs metodele de array, `Task` vs `Promise`, interfețe vs tipuri TypeScript).

## 3. Principiu de lucru: ghidat, nu generat

Agentul **nu generează aplicația sau codul lecțiilor din start**. Pentru fiecare concept se urmează ciclul:

1. **Explicație** scurtă a conceptului (fără jargon inutil, cu analogie C#).
2. **Exemplu mic** – doar cât să ilustreze ideea.
3. **Exercițiu** – cursantul scrie codul; agentul oferă mai întâi indicii, nu soluția.
4. **Aplicare** în aplicația ReactBasics (cursantul adaugă funcționalitatea).
5. **Review și verificare** – agentul verifică codul, explică greșelile, apoi pune 1–3 întrebări de înțelegere.
6. **Rezumat** al termenilor învățați; se trece la următorul concept doar după ce cursantul confirmă că a înțeles.

Un singur concept pe rând.

## 4. Stack tehnic

| Aspect | Decizie |
| --- | --- |
| Build tool | Vite |
| UI | React (componente funcționale + hooks) |
| Limbaj | TypeScript, de la început |
| Teste | Vitest + React Testing Library |
| Calitate cod | ESLint (+ Prettier) |
| Limba conținutului aplicației (UI, lecții) | Engleză |

## 5. Curriculum obligatoriu (în ordine)

1. **JavaScript/TypeScript esențial pentru dezvoltatori C#**: `let`/`const`, tipuri, arrow functions, destructuring, spread/rest, module (`import`/`export`), metode de array (`map`, `filter`, `reduce`, `find`), `async`/`await` și `Promise`, closures, `this`, `null`/`undefined`, `===` vs `==`.
2. **Tooling**: Node.js, npm, structura unui proiect Vite, scripturi npm.
3. **JSX**: sintaxă, expresii `{}`, diferențe față de HTML.
4. **Componente**: componente funcționale, compunere, structură de fișiere.
5. **Props** (tipizate) și **children**.
6. **Randare condițională**.
7. **Liste și `key`**.
8. **Evenimente**.
9. **State** – `useState`, imutabilitate, actualizări funcționale.
10. **Formulare controlate**.
11. **Lifting state up** și flux de date unidirecțional.
12. **`useEffect`**, ciclul de viață, cleanup, dependențe.
13. **Data fetching** (`fetch`, stări loading/error).
14. **`useRef`**.
15. **`useContext`**.
16. **`useReducer`**.
17. **Custom hooks**.
18. **Performanță**: `React.memo`, `useMemo`, `useCallback`, când (nu) se folosesc.
19. **Routing** (React Router).
20. **Testare**: Vitest, React Testing Library, interogări accesibile, simularea evenimentelor; legătura cu experiența de QA.
21. **Structura proiectului și bune practici**.
22. **Mini-proiect final** care combină conceptele de mai sus.

## 6. Criterii de acceptare pentru fiecare concept

Un concept este considerat parcurs când:

- [ ] a fost explicat cu o analogie C# (unde este relevantă);
- [ ] există un exemplu mic și clar;
- [ ] cursantul a scris el însuși codul exercițiului;
- [ ] conceptul a fost aplicat în aplicație;
- [ ] există cel puțin un test sau o verificare manuală descrisă;
- [ ] cursantul a răspuns corect la întrebările de înțelegere;
- [ ] termenii noi au fost rezumați (glosar).

## 7. Cerințe non-funcționale

- Cod simplu și lizibil, componente mici, nume clare.
- Accesibilitate de bază (HTML semantic, etichete pentru câmpuri) – relevant și pentru testarea automată.
- Progresul cursantului se păstrează local (de ex. în `localStorage`), fără backend.
- Fără dependențe care nu sunt necesare conceptului curent.
- Mesajele de eroare și explicațiile sunt prietenoase pentru începători.

## 8. În afara scopului

- Backend și baze de date.
- Next.js / SSR.
- Biblioteci externe de state management (Redux, Zustand etc.).
- Cursuri avansate de CSS.

## 9. Fișiere de instrucțiuni pentru agenți

- **AGENTS.md** – fișierul principal; **toate** convențiile se scriu doar aici.
- **CLAUDE.md** și **.github/copilot-instructions.md** – conțin doar o referință către AGENTS.md, fără a copia conținutul.

## 10. Reguli de limbă

- `docs/requirements.md` – română.
- `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `README.md` – engleză.
- Conținutul aplicației (UI, lecții, comentarii în cod) – engleză.
