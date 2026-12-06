<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Agent skills

### Issue tracker

Issues liegen in Linear (Projekt `Förderverein SV Amendingen`, Team-Key `WEI`), Zugriff per Linear-MCP, nicht in GitHub Issues. Code und PRs bleiben auf GitHub. See `docs/agents/issue-tracker.md`.

### Triage labels

Die fünf Standard-Labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` und `docs/adr/` im Repo-Root. See `docs/agents/domain.md`.

## Pakete

Pakete sind Deep Modules: vor dem Anlegen oder Importieren eines Pakets [src/packages/README.md](./src/packages/README.md) lesen.

## Checks

Vor jedem Commit `bun run check` ausführen und erst bei grünem Ergebnis committen. Der Befehl prüft Formatierung, Lint (ohne Warnungen), Typen und Tests.

- Formatierung macht Prettier (`.prettierrc.json`, Breite 120, Tailwind-Klassen sortiert). `bun run format` formatiert alles. Markdown bleibt unformatiert.
- Der Pre-commit-Hook (`.husky/pre-commit`) formatiert gestagte Dateien, prüft ihre Größe und lintet sie mit ESLint. Parallel laufen Typecheck und Modulgrenzen. Tests laufen nicht im Hook.
- Code-Dateien über etwa 5.000 Tokens (Bytes / 4) blockieren den Commit (`scripts/dateigroesse-pruefen.ts`). Wer eine solche Datei anfasst, teilt sie auf. Die Fehlermeldung sagt, wie.
- Die CI (`.github/workflows/ci.yml`) führt `bun run check` auf jedem Push aus und baut zusätzlich mit `bun run build`. Sie ist die einzige harte Sperre. Den Hook mit `HUSKY=0` zu überspringen ist nur für reine Formatierungs-Commits gedacht.
- Mutation-Tests laufen nur auf Ansage: `bun run test:mutation` mutiert die gegenüber `origin/main` geänderten Zeilen in `src/`. Überlebende Mutanten heißen, dass ein Test fehlt. Dann den Test verschärfen, nicht den Code.

- `lint` und `typecheck` erzeugen zuerst die Next-Routentypen (`bun run typegen`). Ein nacktes `eslint` oder `tsc` scheitert ohne sie an `RouteContext`.
- Tests laufen mit `bun test` und liegen als `*.test.ts` neben dem Code. `test/setup.ts` neutralisiert `server-only` und setzt einen Test-`ANTRAG_SECRET`.
- Neue reine Logik in `src/lib/` bekommt einen Test. PocketBase, Resend und Server Actions sind nicht abgedeckt.

## Typen und Validierung

ESLint läuft mit Typinformation und erzwingt:

- Kein `any`, kein Non-Null-`!`, keine Casts mit `as` (nur `as const`). Ungeprüfte `any`-Werte (z. B. aus `JSON.parse`) dürfen nicht weiterfließen.
- Promises werden abgewartet. In JSX-Handlern `void` davor: `onSubmit={(e) => void handleSubmit(onSubmit)(e)}`.

Umgebungsvariablen liest nur `src/lib/env.ts` (`env()`, Zod-Schema). ESLint sperrt `process.env` überall sonst in `src/`. Neue Variablen kommen ins Schema und in `.env.example`.

PocketBase-Filter werden nie per Template-String oder `+` zusammengebaut, sondern mit Platzhaltern: `pb.filter("feld = {:wert}", { wert })`. Die eigene Regel `verein/kein-zusammengesetzter-filter` (`lint-regeln/`) erzwingt das.

Daten unbekannter Form werden mit Zod geparst, der Typ kommt per `z.infer` aus dem Schema. Das gilt für Formulareingaben, Server-Action-Argumente, `FormData`, Token-Inhalte (`unseal(token, schema)`) und Fehlerantworten fremder Dienste.

Jedes Formular prüft im Browser und in der Server Action mit demselben Schema aus `src/lib/schemas.ts`. Im Browser per react-hook-form mit `zodResolver`, wo das nicht passt (Admin-Login mit `useActionState`, Unterschrift) per `safeParse` vor dem Senden. Server Actions nehmen `eingabe: unknown` und rufen zuerst `safeParse`.
