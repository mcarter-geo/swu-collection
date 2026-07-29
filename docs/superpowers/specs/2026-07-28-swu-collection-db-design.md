# SWU Collection Database — Design

**Date:** 2026-07-28
**Status:** Approved by user (brainstorming session)

## Purpose

A SQL Server database for analyzing what Star Wars Unlimited (Premier format) decks can be
built from the user's physical collection. The user tags cards with custom archetype/function
labels (aggro, draw, resurrect, …) and uses those tags plus card attributes to brew and
validate decks against what they actually own.

## Context and constraints

- Source data: `SWU-Collection.json` — 5,259 records covering 5 Premier-legal sets
  (ASH, JTL, LAW, LOF, SEC). **One record per printing/variant** (Normal, Foil, Hyperspace,
  Hyperspace Foil, Prestige, Prestige Foil, Prestige Serialized, Showcase), each with its own
  owned `Count`. Only ~1,318 logical cards exist.
- The JSON is a recurring export from a collection tracker. It will be re-imported as the
  collection grows. It carries no custom tags and never will.
- User is fluent in C# and MSSQL; chose **database-first** — no application initially,
  SSMS is the interface. An app may come later.
- Game rules reference: `SWH_Comp_Rules_v8_0_e26603c6e1.pdf` (Premier deck rules: exactly
  1 leader + 1 base, minimum 50 main-deck cards, max 3 copies per card name+subtitle,
  off-aspect cards cost +2 resources per aspect icon not provided by leader/base).

### Facts verified in the data (these drove the design)

1. `(Set, Number)` is unique across all 5,259 records → natural key for printings.
2. `cid` is per-printing and sometimes empty → cannot be the logical-card key.
   Logical card identity = `(Name, Subtitle)`.
3. Reprints exist across sets (e.g., Grassroots Resistance in ASH and SEC). Same
   name+subtitle = same card for deck legality; owned copies pool across sets and variants.
4. 81 records have **doubled aspect icons** (e.g., DJ = `['Cunning', 'Cunning']`) →
   aspects must store an icon count, not just presence.
5. Bases have empty `Cost`/`Power`; events have empty `Power`/`HP` → numeric columns nullable.
6. 2,778 records have empty `Subtitle` → store as `''` (not NULL) so the
   `(Name, Subtitle)` unique constraint and joins behave.
7. Multi-valued fields (`Aspects`, `Traits`, `Keywords`, `Arenas`) are Python-style list
   strings: `"['Aggression', 'Cunning']"`. Values come from fixed vocabularies with no
   embedded apostrophes; single→double quote replacement yields valid JSON for `OPENJSON`.

## Decisions

| Decision | Choice | Alternatives considered |
| --- | --- | --- |
| Engine | SQL Server 2025 Developer, local instance `.\SQL2K25` (chosen during planning; user installing). Database created with `Latin1_General_100_CI_AS_SC_UTF8` collation so `OPENROWSET SINGLE_CLOB` decodes the UTF-8 JSON (accented card names) in pure T-SQL | PostgreSQL (better fuzzy/text search — irrelevant at ~1.3K short texts; `LIKE` is instant and tags carry semantics); SQLite (portability not needed, weaker SSMS/T-SQL fit); existing SQL 2017 instance `.\SQL2K17` (no UTF-8 support — would force a PowerShell pre-step into every import) |
| Import mechanism | Pure T-SQL stored procedure with `OPENROWSET BULK` + `OPENJSON` | C# console importer (deferred until an app exists; can replace the proc later) |
| Tag shape | Simple labels, many-to-many | Categorized tags; tags with strength ratings (both deferred — schema can evolve) |
| Tag/count authority | Tags live **only** in the DB and survive re-imports; JSON owns card data + counts | JSON as master for everything; one-time seed |
| Deck storage | Saved decks with legality/ownership views, from day one | Physical-copy allocation across decks (deferred); no decks (rejected) |
| Rule enforcement | Hard constraints only where always true (quantity 1–3, FKs, unique keys); softer legality (50-card min, leader/base type, ownership) surfaced by views | Triggers blocking illegal saves (rejected — work-in-progress brews must be saveable) |

## Schema

Database: `SWUCollection`. Two zones with different ownership.

### Zone 1 — imported data (refreshed by every import)

- **`CardSet`** — reference table seeded manually in the schema script (not by import):
  `SetCode CHAR(3) PK`, `SetName`, `ReleaseOrder INT`. Exists because set codes don't sort
  chronologically; `ReleaseOrder` is the authority for "newest set" in import step 4.
  Seed order (per user, oldest → newest): JTL = 1, LOF = 2, SEC = 3, LAW = 4, ASH = 5.
- **`Card`** — one row per logical card.
  `CardId INT IDENTITY PK`, `Name`, `Subtitle` (`''` when none; `UNIQUE(Name, Subtitle)`),
  `Type` (Leader | Base | Unit | Event | Upgrade), `Cost NULL`, `Power NULL`, `HP NULL`,
  `FrontText`, `BackText`, `EpicAction`, `IsUnique BIT`, `IsDoubleSided BIT`.
- **`CardAspect`** — `CardId FK`, `Aspect`, `IconCount` (DJ → one row: Cunning, 2).
  PK `(CardId, Aspect)`.
- **`CardTrait`** / **`CardKeyword`** / **`CardArena`** — `CardId FK` + value; PK on both.
- **`Printing`** — one row per physical printing.
  `PrintingId INT IDENTITY PK`, `CardId FK`, `SetCode CHAR(3)`, `Number INT`
  (`UNIQUE(SetCode, Number)`), `VariantType`, `Cid BIGINT NULL`, `CountOwned INT`.

Total playable copies of a card = `SUM(CountOwned)` over all its printings, capped at 3
for deck purposes.

### Zone 2 — user data (import never touches these tables)

- **`Tag`** — `TagId INT IDENTITY PK`, `Name` (`UNIQUE`).
- **`CardTag`** — PK `(CardId, TagId)`, FKs to both. Tags attach at the logical-card level:
  tagging Grogu once covers every printing and set.
- **`Deck`** — `DeckId INT IDENTITY PK`, `Name`, `LeaderCardId FK → Card`,
  `BaseCardId FK → Card`, `Notes`, `CreatedAt`.
- **`DeckCard`** — PK `(DeckId, CardId)`, `Quantity INT CHECK (1–3)`.

## Import pipeline — `usp_ImportCollection`

Idempotent; safe to run after every JSON re-export. All-or-nothing transaction.

1. **Read**: `OPENROWSET(BULK 'c:\Projects\swu-collection\SWU-Collection.json', SINGLE_CLOB)`
   (path is a proc parameter with this default). Fallback signature accepts the JSON
   as an `NVARCHAR(MAX)` parameter if filesystem permissions are a nuisance (SQL Server
   service account must otherwise read the folder).
2. **Stage**: `OPENJSON` into a staging temp table, normalizing as it lands:
   empty-string numerics → `NULL`; missing `Subtitle` → `''`; `"TRUE"`/`"FALSE"` → bits.
3. **Validate**: abort (rollback + result set of offending rows) on missing names,
   non-numeric stats, duplicate `(Set, Number)`, or a set code not present in `CardSet`
   (the fix is one manual `CardSet` insert when a new set releases). No partial imports.
4. **Upsert `Card`** keyed on `(Name, Subtitle)`. Canonical text/stats per card come from a
   deterministic winner among its printings: newest set first (highest
   `CardSet.ReleaseOrder`), `Normal` variant preferred
   (so errata'd reprint text wins). Existing rows update in place — **`CardId` is stable
   across imports**, keeping tags and decks valid. Import never deletes `Card` rows.
5. **Rebuild child tables** (`CardAspect` with `IconCount`, `CardTrait`, `CardKeyword`,
   `CardArena`) by delete-and-reinsert — pure derived data, trivial at this size.
   List-string parsing per fact 7 above.
6. **Upsert `Printing`** keyed on `(SetCode, Number)` — refreshes `CountOwned`,
   `VariantType`, `CardId`. This step syncs collection counts.
7. **Log**: insert an `ImportLog` row (timestamp, cards inserted/updated, printings
   inserted/updated) and return it as the proc's summary result.

Zone 2 tables are not referenced anywhere in the proc — tag/deck safety by construction.

## Analysis layer

- **`vCard`** — the daily-driver browse view. One row per logical card: identity, type,
  stats, `Aspects`/`Traits`/`Keywords`/`Arenas` as comma-joined strings (`STRING_AGG`),
  `Tags` likewise, `TotalOwned`, `PlayableCopies` (= min(TotalOwned, 3)).
  Example use: `WHERE Tags LIKE '%draw%' AND Aspects LIKE '%Cunning%' AND TotalOwned > 0`.
  Normalized child tables remain available for precise joins.
- **`fn_CardsForDeck(@LeaderCardId, @BaseCardId)`** — inline TVF returning every owned card
  with computed `MissingIcons`: per aspect, `max(0, card icons − (leader + base icons))`,
  summed. Doubled icons handled via `IconCount`. `MissingIcons = 0` → on-aspect;
  each missing icon costs +2 resources per game rules.
- **`vDeckSummary`** — per deck: main-deck total, `MinDeckMet` (≥ 50) flag, leader-is-Leader
  and base-is-Base flags, ownership-shortfall count, total off-aspect icons.
- **`vDeckProblems`** — one row per concrete issue ("need 3 Vanquish, own 2",
  "Base slot holds a Unit", "card X off-aspect by 2 icons"). Empty = legal and buildable.
- **`vDeckCurve`** — per deck cost curve, split by card type.
- **`vDeckTags`** — per deck tag distribution ("6 draw, 9 removal, 2 resurrect") — the
  archetype-shape payoff of the tagging effort.

## Deliverables and layout

Rerunnable scripts, tracked in git (repo to be initialized in `c:\Projects\swu-collection`):

```text
sql/
  01-schema.sql          -- tables, constraints, indexes (idempotent create-or-alter)
  02-import.sql          -- usp_ImportCollection + ImportLog
  03-views.sql           -- vCard, fn_CardsForDeck, vDeck* views
  verify.sql             -- post-import assertions (below)
docs/superpowers/specs/  -- this document
```

## Verification (`verify.sql`)

Assertion queries that `THROW` on mismatch:

1. `Printing` row count = JSON record count (currently 5,259).
2. Grogu "Charming Companion" resolves to one `Card` with 3 printings; `TotalOwned` = 1.
3. Grassroots Resistance pools counts across ASH and SEC printings into one card.
4. DJ has `CardAspect` row (Cunning, IconCount = 2).
5. Idempotency: second consecutive import run reports 0 `Card`/`Printing` inserts or
   updates (child-table rebuilds always rewrite rows and are excluded from the check).
6. Tag survival: a `CardTag` row created before re-import still exists after it.

## Out of scope (explicitly deferred)

- Any application (console/web/desktop) — revisit after the DB proves out what's useful.
- Tag categories or strength ratings.
- Physical-copy allocation across built decks.
- Fuzzy name matching (would be app-layer or MSSQL FTS later if ever needed).
- Auto-suggestion of complete decks; the DB supports human-driven brewing and validation.
