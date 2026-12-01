# Changelog

## Unreleased

- **Security (development tools only):** `minimatch` 11.0.10 (GHSA-g3hv-75wg-m249, denial of service through glob-part amplification, published 2026-10-30; GHSA-cf2h-pxjq-68xw, quadratic compile time for long wildcard patterns in 11.0.0 to 11.0.6, published 2026-12-01). It is pulled in by ESLint and typescript-eslint, not by the published package; both now declare `^11`, so the npm override that pinned 11.0.1 is gone. `npm audit` reports 0 vulnerabilities again.
- **`parl_abgeordnete`:** a full-mode list that would pass 18,000 characters is printed compact by itself and says so. Measured live: all current members with `limit=100` went from 20,151 to 13,201 characters, above the size bound of the other tools before. `structuredContent` stays complete.

## 0.5.1

- **Docs:** the README shipped inside the npm package now explains the install with `npx -y parlament-at-mcp` (Claude Desktop, Claude Code, VS Code, Cursor, Windsurf). The README of 0.5.0 on npmjs.com still described building from source. No code changes.

## 0.5.0 (beta, first public release)

- **Compact lists:** `kompakt=true` on `parl_anfragen`, `parl_gegenstaende`, `parl_sitzungen` and `parl_abgeordnete` prints one line per hit (citation, date, shortened subject, link). Measured live on 50-hit lists: 34-50 % less text. `structuredContent` stays complete.
- **New tool `parl_beschluesse`:** what a plenary session decided per agenda item, with the vote by party, later steps (e.g. Bundesrat), press releases and agenda links.
- **Security:** `zod` 4.6.7 (GHSA-mrhx-c7xc-m3w5, memory exhaustion when validating very large arrays; relevant for the HTTP mode) and Vitest 4 with Vite 6.4 (development tools only: Vitest UI, Vite dev server, esbuild, tinypool advisories). `npm audit` reports 0 vulnerabilities.
- **New tool `parl_suche`:** full-text search across all plenary speeches of Nationalrat and Bundesrat (and press releases, items). Exact phrases (`modus="phrase"`), speaker, legislative period, date range, sort order; every speech hit names the arguments for `parl_rede`. New prompt `faktencheck` that separates "was it said" from "is it true".
- **`parl_rede`:** paragraphs are numbered (`[1]`, `[2]`, …) so a quote can name its paragraph, and `absaetze="5-9"` fetches just those paragraphs.
- **`parl_gegenstaende`:** also lists petitions (`PET`), citizens' initiatives (`BI`) and EU documents (`EU`); `parl_gegenstand` shows the press releases of an item.
- **Fix:** `parl_gegenstaende` now really returns the newest items first. The Parliament's list has no useful default order (a 2025 bill came before a 2026 one); the tool asks for the sort explicitly.
- **Fix:** `parl_rede` continuation windows no longer cut a word in two when a paragraph is longer than half the window (they end at the last space).
- **Tests:** 332 (was 170), branch coverage 88 % (was 74 %); property-style tests for `windowText`, `fetchSlice`, `parseLegisPeriod`, `truncate`; every tool's error paths.
- Removed unreachable `?? default` fallbacks on arguments the schema already defaults.
- CI on Linux and Windows (Node 20/22), Dependabot; ESLint 10, cheerio 1.2. Vitest 4 with Vite 6 (Vitest 5 requires Node 22+, the project supports Node 20).
- LF line endings everywhere (`.gitattributes`): Windows runners used to check files out with CRLF and failed the format check.

## 0.4.0

- **New tools:** `parl_ausschuesse` (committees; with `suche=` also chairs, tasks, latest agendas, assigned items), `parl_person` (biography and mandates),
  `parl_reden_person` (all plenary speeches of a person).
- **`parl_abgeordnete`:** current members of the Nationalrat and Bundesrat are marked (club, constituency, state) and filterable (`nur_aktuell`, `klub`, `bundesland`).
- **Structured output:** the list tools return `structuredContent` with an `outputSchema` next to the text.
- **Prompts:** five research workflows (`rede_recherchieren`, `gesetz_verfolgen`, `anfragen_zum_thema`, `ausschuss_ueberblick`, `abgeordnete_profil`).
- **HTTP mode:** stateless Streamable-HTTP endpoint (`npm run start:http`), `/healthz`, Host-header allow-list, body limit; Dockerfile.
- **Robustness:** optional blocks of detail pages are lenient (a changed block is omitted, the rest still works); a live canary suite
  (`npm run test:integration`) checks that every list and page still has the columns the parsers read.
- **Fix:** column positions come from the header index, not from `rnr` (the member list skips a number and shifted two columns).
- **Quality:** ESLint, Prettier, coverage (`npm run test:coverage`), `SECURITY.md`, `CONTRIBUTING.md`, issue and PR templates, `server.json`.

## 0.3.0

- `parl_sitzungen`, `parl_sitzung`, `parl_rede` (single speeches from the protocol), `parl_gegenstaende`; procedure, vote and Bundesgesetzblatt in `parl_gegenstand`.

## 0.2.0

- `parl_anfragen`, `parl_gegenstand`; paging over the Parliament's 50-row pages.

## 0.1.0

- Client, `parl_abgeordnete`, MCP wiring.
