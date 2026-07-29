# SWU Collection Database Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A SQL Server database that imports the SWU-Collection.json card export, holds user-authored tags and decks, and answers deck-brewing questions (what can I build, is it legal, do I own it) through views.

**Architecture:** Pure T-SQL on a local SQL Server 2025 instance. One database (`SWUCollection`, UTF-8 collation), split into an imported zone (`Card`, `Printing`, child attribute tables — rewritten by `usp_ImportCollection`) and a user zone (`Tag`, `CardTag`, `Deck`, `DeckCard` — never touched by import). Analysis is delivered as views and one inline table function. No application code.

**Tech Stack:** SQL Server 2025 Developer Edition (instance `.\SQL2K25`), sqlcmd, git. Spec: `docs/superpowers/specs/2026-07-28-swu-collection-db-design.md`.

## Global Constraints

- Target instance: `.\SQL2K25` (SQL Server 2025 Developer Edition). The user is installing it; Task 1 Step 1 verifies it responds — **if it does not, STOP and tell the user; do not fall back to another instance.**
- Database name: `SWUCollection`, created with collation `Latin1_General_100_CI_AS_SC_UTF8`. The UTF-8 collation is load-bearing: it makes `OPENROWSET ... SINGLE_CLOB` interpret the UTF-8 JSON file correctly (card names contain é, Î). Do not create the database with any other collation.
- Run all SQL via: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i <file>` (or `-Q "<query>"`). `-E` = Windows auth, `-b` = exit code 1 on SQL error. Omit `-d SWUCollection` only for `01-schema.sql`, which creates the database.
- Collection file path (import proc default parameter): `c:\Projects\swu-collection\SWU-Collection.json`.
- The import proc must never reference `Tag`, `CardTag`, `Deck`, or `DeckCard`.
- Every script must be rerunnable: `CREATE OR ALTER` for proc/views/function, `IF OBJECT_ID(...) IS NULL` guards for tables, idempotent seed inserts.
- All object names, column names, and expected values in this plan are exact — later tasks and the verify script depend on them.
- Expected data values (measured from the current JSON, 2026-07-29): 5,259 printings; 1,315 logical cards; sets ASH/JTL/LAW/LOF/SEC; Grogu "Charming Companion" = 1 card, 3 printings, 1 owned; Grassroots Resistance = printings in ASH and SEC, 14 total owned; DJ "Need a Lift?" = Cunning×2; Fennec Shand leader = ASH/2 (Aggression, Cunning); Ancient Henge base = ASH/287 (Aggression).
- Commit after each task with the message given in the task's final step.

---

### Task 1: Database and schema (`sql/01-schema.sql`)

**Files:**
- Create: `sql/01-schema.sql`

**Interfaces:**
- Produces tables (all in `dbo`): `CardSet(SetCode CHAR(3) PK, SetName NVARCHAR(100), ReleaseOrder INT UNIQUE)`, `Card(CardId INT IDENTITY PK, Name NVARCHAR(200), Subtitle NVARCHAR(200) DEFAULT '', Type NVARCHAR(20), Cost INT NULL, Power INT NULL, HP INT NULL, FrontText/BackText/EpicAction NVARCHAR(MAX), IsUnique BIT, IsDoubleSided BIT, UNIQUE(Name, Subtitle))`, `CardAspect(CardId, Aspect NVARCHAR(20), IconCount INT, PK(CardId, Aspect))`, `CardTrait(CardId, Trait NVARCHAR(50), PK both)`, `CardKeyword(CardId, Keyword NVARCHAR(50), PK both)`, `CardArena(CardId, Arena NVARCHAR(20), PK both)`, `Printing(PrintingId INT IDENTITY PK, CardId FK, SetCode CHAR(3) FK→CardSet, Number INT, VariantType NVARCHAR(40), Cid BIGINT NULL, CountOwned INT, UNIQUE(SetCode, Number))`, `Tag(TagId INT IDENTITY PK, Name NVARCHAR(50) UNIQUE)`, `CardTag(CardId, TagId, PK both)`, `Deck(DeckId INT IDENTITY PK, Name NVARCHAR(100), LeaderCardId FK→Card, BaseCardId FK→Card, Notes NVARCHAR(MAX) DEFAULT '', CreatedAt DATETIME2 DEFAULT SYSDATETIME())`, `DeckCard(DeckId FK, CardId FK, Quantity INT CHECK 1–3, PK(DeckId, CardId))`.
- Seeds `CardSet`: JTL=1, LOF=2, SEC=3, LAW=4, ASH=5 (oldest→newest, per user).

- [ ] **Step 1: Verify the instance responds (STOP if not)**

Run: `sqlcmd -S ".\SQL2K25" -E -Q "SELECT @@VERSION, SERVERPROPERTY('Edition')" -b -l 15`
Expected: A version string containing "SQL Server 2025". If connection fails, STOP — report to the user that `.\SQL2K25` is not reachable (they may not have finished installing it).

- [ ] **Step 2: Write the failing schema check**

Run: `sqlcmd -S ".\SQL2K25" -E -b -Q "SELECT COUNT(*) FROM SWUCollection.dbo.CardSet"`
Expected: FAIL — "Invalid object name" or "Cannot open database" (database does not exist yet).

- [ ] **Step 3: Write `sql/01-schema.sql`**

```sql
-- SWU Collection database schema. Rerunnable.
-- UTF-8 collation is required: usp_ImportCollection reads the UTF-8 JSON
-- via OPENROWSET SINGLE_CLOB, which decodes using the database collation.
IF DB_ID(N'SWUCollection') IS NULL
BEGIN
  DECLARE @sql NVARCHAR(200) =
    N'CREATE DATABASE SWUCollection COLLATE Latin1_General_100_CI_AS_SC_UTF8;';
  EXEC (@sql);
END
GO
USE SWUCollection;
GO

------------------------------------------------------------------
-- Zone 1: imported card data (refreshed by usp_ImportCollection)
------------------------------------------------------------------
IF OBJECT_ID(N'dbo.CardSet') IS NULL
CREATE TABLE dbo.CardSet (
  SetCode      CHAR(3)       NOT NULL CONSTRAINT PK_CardSet PRIMARY KEY,
  SetName      NVARCHAR(100) NOT NULL,
  ReleaseOrder INT           NOT NULL CONSTRAINT UQ_CardSet_ReleaseOrder UNIQUE
);
GO
-- Seed: release order per user (oldest -> newest). SetName for LAW/ASH not
-- provided; using the code until the user fills in the full name.
INSERT dbo.CardSet (SetCode, SetName, ReleaseOrder)
SELECT v.SetCode, v.SetName, v.ReleaseOrder
FROM (VALUES
  ('JTL', N'Jump to Lightspeed',   1),
  ('LOF', N'Legends of the Force', 2),
  ('SEC', N'Secrets of Power',     3),
  ('LAW', N'LAW',                  4),
  ('ASH', N'ASH',                  5)
) v (SetCode, SetName, ReleaseOrder)
WHERE NOT EXISTS (SELECT 1 FROM dbo.CardSet cs WHERE cs.SetCode = v.SetCode);
GO

IF OBJECT_ID(N'dbo.Card') IS NULL
CREATE TABLE dbo.Card (
  CardId        INT IDENTITY(1,1) CONSTRAINT PK_Card PRIMARY KEY,
  Name          NVARCHAR(200) NOT NULL,
  Subtitle      NVARCHAR(200) NOT NULL CONSTRAINT DF_Card_Subtitle DEFAULT (N''),
  Type          NVARCHAR(20)  NOT NULL CONSTRAINT CK_Card_Type
                CHECK (Type IN (N'Leader', N'Base', N'Unit', N'Event', N'Upgrade')),
  Cost          INT           NULL,
  Power         INT           NULL,
  HP            INT           NULL,
  FrontText     NVARCHAR(MAX) NOT NULL CONSTRAINT DF_Card_FrontText  DEFAULT (N''),
  BackText      NVARCHAR(MAX) NOT NULL CONSTRAINT DF_Card_BackText   DEFAULT (N''),
  EpicAction    NVARCHAR(MAX) NOT NULL CONSTRAINT DF_Card_EpicAction DEFAULT (N''),
  IsUnique      BIT           NOT NULL,
  IsDoubleSided BIT           NOT NULL,
  CONSTRAINT UQ_Card_Name_Subtitle UNIQUE (Name, Subtitle)
);
GO
IF OBJECT_ID(N'dbo.CardAspect') IS NULL
CREATE TABLE dbo.CardAspect (
  CardId    INT          NOT NULL CONSTRAINT FK_CardAspect_Card REFERENCES dbo.Card (CardId),
  Aspect    NVARCHAR(20) NOT NULL,
  IconCount INT          NOT NULL CONSTRAINT CK_CardAspect_IconCount CHECK (IconCount >= 1),
  CONSTRAINT PK_CardAspect PRIMARY KEY (CardId, Aspect)
);
GO
IF OBJECT_ID(N'dbo.CardTrait') IS NULL
CREATE TABLE dbo.CardTrait (
  CardId INT          NOT NULL CONSTRAINT FK_CardTrait_Card REFERENCES dbo.Card (CardId),
  Trait  NVARCHAR(50) NOT NULL,
  CONSTRAINT PK_CardTrait PRIMARY KEY (CardId, Trait)
);
GO
IF OBJECT_ID(N'dbo.CardKeyword') IS NULL
CREATE TABLE dbo.CardKeyword (
  CardId  INT          NOT NULL CONSTRAINT FK_CardKeyword_Card REFERENCES dbo.Card (CardId),
  Keyword NVARCHAR(50) NOT NULL,
  CONSTRAINT PK_CardKeyword PRIMARY KEY (CardId, Keyword)
);
GO
IF OBJECT_ID(N'dbo.CardArena') IS NULL
CREATE TABLE dbo.CardArena (
  CardId INT          NOT NULL CONSTRAINT FK_CardArena_Card REFERENCES dbo.Card (CardId),
  Arena  NVARCHAR(20) NOT NULL,
  CONSTRAINT PK_CardArena PRIMARY KEY (CardId, Arena)
);
GO
IF OBJECT_ID(N'dbo.Printing') IS NULL
CREATE TABLE dbo.Printing (
  PrintingId  INT IDENTITY(1,1) CONSTRAINT PK_Printing PRIMARY KEY,
  CardId      INT          NOT NULL CONSTRAINT FK_Printing_Card    REFERENCES dbo.Card (CardId),
  SetCode     CHAR(3)      NOT NULL CONSTRAINT FK_Printing_CardSet REFERENCES dbo.CardSet (SetCode),
  Number      INT          NOT NULL,
  VariantType NVARCHAR(40) NOT NULL,
  Cid         BIGINT       NULL,
  CountOwned  INT          NOT NULL CONSTRAINT DF_Printing_CountOwned DEFAULT (0)
                           CONSTRAINT CK_Printing_CountOwned CHECK (CountOwned >= 0),
  CONSTRAINT UQ_Printing_Set_Number UNIQUE (SetCode, Number)
);
GO
IF NOT EXISTS (SELECT 1 FROM sys.indexes WHERE name = N'IX_Printing_CardId')
CREATE INDEX IX_Printing_CardId ON dbo.Printing (CardId);
GO

------------------------------------------------------------------
-- Zone 2: user data (never touched by import)
------------------------------------------------------------------
IF OBJECT_ID(N'dbo.Tag') IS NULL
CREATE TABLE dbo.Tag (
  TagId INT IDENTITY(1,1) CONSTRAINT PK_Tag PRIMARY KEY,
  Name  NVARCHAR(50) NOT NULL CONSTRAINT UQ_Tag_Name UNIQUE
);
GO
IF OBJECT_ID(N'dbo.CardTag') IS NULL
CREATE TABLE dbo.CardTag (
  CardId INT NOT NULL CONSTRAINT FK_CardTag_Card REFERENCES dbo.Card (CardId),
  TagId  INT NOT NULL CONSTRAINT FK_CardTag_Tag  REFERENCES dbo.Tag (TagId),
  CONSTRAINT PK_CardTag PRIMARY KEY (CardId, TagId)
);
GO
IF OBJECT_ID(N'dbo.Deck') IS NULL
CREATE TABLE dbo.Deck (
  DeckId       INT IDENTITY(1,1) CONSTRAINT PK_Deck PRIMARY KEY,
  Name         NVARCHAR(100) NOT NULL,
  LeaderCardId INT           NOT NULL CONSTRAINT FK_Deck_Leader REFERENCES dbo.Card (CardId),
  BaseCardId   INT           NOT NULL CONSTRAINT FK_Deck_Base   REFERENCES dbo.Card (CardId),
  Notes        NVARCHAR(MAX) NOT NULL CONSTRAINT DF_Deck_Notes DEFAULT (N''),
  CreatedAt    DATETIME2     NOT NULL CONSTRAINT DF_Deck_CreatedAt DEFAULT (SYSDATETIME())
);
GO
IF OBJECT_ID(N'dbo.DeckCard') IS NULL
CREATE TABLE dbo.DeckCard (
  DeckId   INT NOT NULL CONSTRAINT FK_DeckCard_Deck REFERENCES dbo.Deck (DeckId),
  CardId   INT NOT NULL CONSTRAINT FK_DeckCard_Card REFERENCES dbo.Card (CardId),
  Quantity INT NOT NULL CONSTRAINT CK_DeckCard_Quantity CHECK (Quantity BETWEEN 1 AND 3),
  CONSTRAINT PK_DeckCard PRIMARY KEY (DeckId, CardId)
);
GO
```

- [ ] **Step 4: Run the schema script**

Run: `sqlcmd -S ".\SQL2K25" -E -b -i sql\01-schema.sql`
Expected: succeeds with no output.

- [ ] **Step 5: Verify tables, seed, and collation**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT COUNT(*) AS Tables FROM sys.tables; SELECT SetCode, ReleaseOrder FROM dbo.CardSet ORDER BY ReleaseOrder; SELECT CAST(DATABASEPROPERTYEX(N'SWUCollection', 'Collation') AS NVARCHAR(100)) AS Collation"`
Expected: Tables = 11; CardSet rows JTL 1, LOF 2, SEC 3, LAW 4, ASH 5; Collation = `Latin1_General_100_CI_AS_SC_UTF8`.

- [ ] **Step 6: Verify rerunnability**

Run: `sqlcmd -S ".\SQL2K25" -E -b -i sql\01-schema.sql` (again)
Expected: succeeds, no errors, still exactly 5 `CardSet` rows.

- [ ] **Step 7: Commit**

```bash
git add sql/01-schema.sql
git commit -m "feat: add SWUCollection schema (card/printing zone, tag/deck zone)"
```

---

### Task 2: Import proc — read, stage, validate (`sql/02-import.sql`)

**Files:**
- Create: `sql/02-import.sql`

**Interfaces:**
- Consumes: all Zone 1 tables from Task 1.
- Produces: `dbo.ImportLog(ImportLogId INT IDENTITY PK, ImportedAt DATETIME2 DEFAULT SYSDATETIME(), StagedRows INT, CardsInserted INT, CardsUpdated INT, PrintingsInserted INT, PrintingsUpdated INT)` and `dbo.usp_ImportCollection(@FilePath NVARCHAR(260) = default path, @Json NVARCHAR(MAX) = NULL)`. In this task the proc stops after validation and returns a one-row result `(StagedRows INT)`. Task 3 replaces the proc body with the full upsert (same file, same signature).
- Error contract (permanent): 50001 file unreadable, 50002 not valid JSON, 50003 validation failed (preceded by a result set of problem descriptions). Validation failures leave the database unchanged.

- [ ] **Step 1: Write the failing test**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "EXEC dbo.usp_ImportCollection"`
Expected: FAIL — "Could not find stored procedure 'dbo.usp_ImportCollection'".

- [ ] **Step 2: Write `sql/02-import.sql`**

```sql
USE SWUCollection;
GO
IF OBJECT_ID(N'dbo.ImportLog') IS NULL
CREATE TABLE dbo.ImportLog (
  ImportLogId       INT IDENTITY(1,1) CONSTRAINT PK_ImportLog PRIMARY KEY,
  ImportedAt        DATETIME2 NOT NULL CONSTRAINT DF_ImportLog_ImportedAt DEFAULT (SYSDATETIME()),
  StagedRows        INT NOT NULL,
  CardsInserted     INT NOT NULL,
  CardsUpdated      INT NOT NULL,
  PrintingsInserted INT NOT NULL,
  PrintingsUpdated  INT NOT NULL
);
GO
CREATE OR ALTER PROCEDURE dbo.usp_ImportCollection
  @FilePath NVARCHAR(260) = N'c:\Projects\swu-collection\SWU-Collection.json',
  @Json     NVARCHAR(MAX) = NULL
AS
BEGIN
  SET NOCOUNT ON;
  SET XACT_ABORT ON;

  -- The UTF-8 database collation is what makes SINGLE_CLOB decode the file
  -- correctly; refuse to run without it rather than silently mangle names.
  IF CAST(DATABASEPROPERTYEX(DB_NAME(), 'Collation') AS NVARCHAR(100)) NOT LIKE N'%UTF8'
    THROW 50001, 'Database collation is not UTF-8; re-create SWUCollection per sql/01-schema.sql.', 1;

  ----------------------------------------------------------------
  -- 1. READ (skipped when @Json is supplied directly)
  ----------------------------------------------------------------
  IF @Json IS NULL
  BEGIN
    DECLARE @sql NVARCHAR(MAX) =
      N'SELECT @j = BulkColumn FROM OPENROWSET(BULK '''
      + REPLACE(@FilePath, N'''', N'''''')
      + N''', SINGLE_CLOB) AS f;';
    EXEC sp_executesql @sql, N'@j NVARCHAR(MAX) OUTPUT', @j = @Json OUTPUT;
    IF @Json IS NULL OR LEN(@Json) = 0
      THROW 50001, 'Import file could not be read or is empty.', 1;
    IF LEFT(@Json, 1) = NCHAR(65279)  -- strip UTF-8 BOM if a future export adds one
      SET @Json = SUBSTRING(@Json, 2, LEN(@Json));
  END

  IF ISJSON(@Json) <> 1
    THROW 50002, 'Input is not valid JSON.', 1;

  ----------------------------------------------------------------
  -- 2. STAGE raw strings (mixed-type fields land as text)
  ----------------------------------------------------------------
  CREATE TABLE #Raw (
    RowNum      INT IDENTITY(1,1),
    SetCode     NVARCHAR(10),
    Number      NVARCHAR(20),
    CountOwned  NVARCHAR(20),
    Name        NVARCHAR(200),
    Subtitle    NVARCHAR(200),
    CardType    NVARCHAR(50),
    Aspects     NVARCHAR(200),
    Traits      NVARCHAR(400),
    Arenas      NVARCHAR(100),
    Cid         NVARCHAR(30),
    Cost        NVARCHAR(20),
    Power       NVARCHAR(20),
    HP          NVARCHAR(20),
    FrontText   NVARCHAR(MAX),
    DoubleSided NVARCHAR(10),
    IsUnique    NVARCHAR(10),
    Keywords    NVARCHAR(400),
    VariantType NVARCHAR(40),
    EpicAction  NVARCHAR(MAX),
    BackText    NVARCHAR(MAX)
  );

  INSERT #Raw (SetCode, Number, CountOwned, Name, Subtitle, CardType, Aspects, Traits,
               Arenas, Cid, Cost, Power, HP, FrontText, DoubleSided, IsUnique, Keywords,
               VariantType, EpicAction, BackText)
  SELECT j.[Set], j.[Number], j.[Count], j.[Name], j.[Subtitle], j.[Type], j.[Aspects],
         j.[Traits], j.[Arenas], j.[cid], j.[Cost], j.[Power], j.[HP], j.[FrontText],
         j.[DoubleSided], j.[Unique], j.[Keywords], j.[VariantType], j.[EpicAction],
         j.[BackText]
  FROM OPENJSON(@Json) WITH (
    [Set]         NVARCHAR(10)  '$.Set',
    [Number]      NVARCHAR(20)  '$.Number',
    [Count]       NVARCHAR(20)  '$.Count',
    [Name]        NVARCHAR(200) '$.Name',
    [Subtitle]    NVARCHAR(200) '$.Subtitle',
    [Type]        NVARCHAR(50)  '$.Type',
    [Aspects]     NVARCHAR(200) '$.Aspects',
    [Traits]      NVARCHAR(400) '$.Traits',
    [Arenas]      NVARCHAR(100) '$.Arenas',
    [cid]         NVARCHAR(30)  '$.cid',
    [Cost]        NVARCHAR(20)  '$.Cost',
    [Power]       NVARCHAR(20)  '$.Power',
    [HP]          NVARCHAR(20)  '$.HP',
    [FrontText]   NVARCHAR(MAX) '$.FrontText',
    [DoubleSided] NVARCHAR(10)  '$.DoubleSided',
    [Unique]      NVARCHAR(10)  '$.Unique',
    [Keywords]    NVARCHAR(400) '$.Keywords',
    [VariantType] NVARCHAR(40)  '$.VariantType',
    [EpicAction]  NVARCHAR(MAX) '$.EpicAction',
    [BackText]    NVARCHAR(MAX) '$.BackText'
  ) j;

  ----------------------------------------------------------------
  -- 3. VALIDATE — abort with a problem list; nothing written yet
  ----------------------------------------------------------------
  CREATE TABLE #Problems (Problem NVARCHAR(400));

  INSERT #Problems
  SELECT CONCAT(N'Row ', RowNum, N': missing Name')
  FROM #Raw WHERE Name IS NULL OR Name = N'';

  INSERT #Problems
  SELECT CONCAT(N'Row ', RowNum, N': unknown set code "', SetCode,
                N'" - INSERT it into dbo.CardSet with its ReleaseOrder, then re-run')
  FROM #Raw r
  WHERE NOT EXISTS (SELECT 1 FROM dbo.CardSet cs WHERE cs.SetCode = r.SetCode);

  INSERT #Problems
  SELECT CONCAT(N'Duplicate printing ', SetCode, N'/', Number, N' appears ', COUNT(*), N' times')
  FROM #Raw GROUP BY SetCode, Number HAVING COUNT(*) > 1;

  INSERT #Problems
  SELECT CONCAT(N'Row ', RowNum, N' (', Name, N'): non-numeric Number/Count/Cost/Power/HP/cid')
  FROM #Raw
  WHERE TRY_CAST(Number AS INT) IS NULL
     OR TRY_CAST(CountOwned AS INT) IS NULL
     OR TRY_CAST(CountOwned AS INT) < 0
     OR (NULLIF(Cost,  N'') IS NOT NULL AND TRY_CAST(Cost  AS INT)    IS NULL)
     OR (NULLIF(Power, N'') IS NOT NULL AND TRY_CAST(Power AS INT)    IS NULL)
     OR (NULLIF(HP,    N'') IS NOT NULL AND TRY_CAST(HP    AS INT)    IS NULL)
     OR (NULLIF(Cid,   N'') IS NOT NULL AND TRY_CAST(Cid   AS BIGINT) IS NULL);

  INSERT #Problems
  SELECT CONCAT(N'Row ', RowNum, N' (', Name, N'): unknown card Type "', CardType, N'"')
  FROM #Raw
  WHERE CardType IS NULL
     OR CardType NOT IN (N'Leader', N'Base', N'Unit', N'Event', N'Upgrade');

  IF EXISTS (SELECT 1 FROM #Problems)
  BEGIN
    SELECT Problem FROM #Problems ORDER BY Problem;
    THROW 50003, 'Import aborted: validation failed. See result set. No data was changed.', 1;
  END

  ----------------------------------------------------------------
  -- 4. CLEAN typed staging
  ----------------------------------------------------------------
  CREATE TABLE #Clean (
    SetCode       CHAR(3)       NOT NULL,
    Number        INT           NOT NULL,
    CountOwned    INT           NOT NULL,
    Name          NVARCHAR(200) NOT NULL,
    Subtitle      NVARCHAR(200) NOT NULL,
    CardType      NVARCHAR(20)  NOT NULL,
    Aspects       NVARCHAR(200) NOT NULL,
    Traits        NVARCHAR(400) NOT NULL,
    Arenas        NVARCHAR(100) NOT NULL,
    Cid           BIGINT        NULL,
    Cost          INT           NULL,
    Power         INT           NULL,
    HP            INT           NULL,
    FrontText     NVARCHAR(MAX) NOT NULL,
    IsDoubleSided BIT           NOT NULL,
    IsUnique      BIT           NOT NULL,
    Keywords      NVARCHAR(400) NOT NULL,
    VariantType   NVARCHAR(40)  NOT NULL,
    EpicAction    NVARCHAR(MAX) NOT NULL,
    BackText      NVARCHAR(MAX) NOT NULL
  );

  INSERT #Clean (SetCode, Number, CountOwned, Name, Subtitle, CardType, Aspects, Traits,
                 Arenas, Cid, Cost, Power, HP, FrontText, IsDoubleSided, IsUnique,
                 Keywords, VariantType, EpicAction, BackText)
  SELECT CAST(SetCode AS CHAR(3)),
         CAST(Number AS INT),
         CAST(CountOwned AS INT),
         Name,
         ISNULL(Subtitle, N''),
         CardType,
         ISNULL(Aspects,  N''),
         ISNULL(Traits,   N''),
         ISNULL(Arenas,   N''),
         TRY_CAST(NULLIF(Cid,   N'') AS BIGINT),
         TRY_CAST(NULLIF(Cost,  N'') AS INT),
         TRY_CAST(NULLIF(Power, N'') AS INT),
         TRY_CAST(NULLIF(HP,    N'') AS INT),
         ISNULL(FrontText, N''),
         CASE WHEN UPPER(ISNULL(DoubleSided, N'')) = N'TRUE' THEN 1 ELSE 0 END,
         CASE WHEN UPPER(ISNULL(IsUnique,    N'')) = N'TRUE' THEN 1 ELSE 0 END,
         ISNULL(Keywords, N''),
         ISNULL(VariantType, N''),
         ISNULL(EpicAction, N''),
         ISNULL(BackText, N'')
  FROM #Raw;

  -- Task 3 replaces everything below with the real upsert.
  SELECT COUNT(*) AS StagedRows FROM #Clean;
END
GO
```

- [ ] **Step 3: Run the script, then the proc against the real file**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\02-import.sql`
Then: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "EXEC dbo.usp_ImportCollection"`
Expected: `StagedRows = 5259`. If this errors with an OPENROWSET access problem, the service account can't read the folder — grant `NT SERVICE\MSSQL$SQL2K25` read access to `c:\Projects\swu-collection` and retry.

- [ ] **Step 4: Verify the validation path rejects bad data**

Shell quoting of inline JSON is fragile, so write this test to the scratchpad as `import-validation-test.sql` and run it with `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i <scratchpad>\import-validation-test.sql`:

```sql
-- Expect error 50003 with a problem list: duplicate ASH/1 and unknown set ZZZ.
EXEC dbo.usp_ImportCollection @Json = N'[
  {"Set":"ASH","Number":1,"Count":1,"Name":"A","Type":"Unit"},
  {"Set":"ASH","Number":1,"Count":1,"Name":"B","Type":"Unit"},
  {"Set":"ZZZ","Number":2,"Count":1,"Name":"C","Type":"Unit"}]';
```

Expected: FAIL (exit code 1) with error 50003, preceded by a result set listing the duplicate `ASH/1` and unknown set `ZZZ` problems.

- [ ] **Step 5: Verify UTF-8 decoding survived staging**

The proc's staging is temp-table-scoped, so probe the read path directly. Write to the scratchpad as `utf8-probe.sql` and run with `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i <scratchpad>\utf8-probe.sql`:

```sql
DECLARE @j NVARCHAR(MAX);
DECLARE @sql NVARCHAR(MAX) =
  N'SELECT @x = BulkColumn FROM OPENROWSET(BULK
    ''c:\Projects\swu-collection\SWU-Collection.json'', SINGLE_CLOB) f';
EXEC sp_executesql @sql, N'@x NVARCHAR(MAX) OUTPUT', @x = @j OUTPUT;
SELECT CASE WHEN @j LIKE N'%' + NCHAR(233) + N'%'
            THEN 'UTF8-OK' ELSE 'UTF8-BROKEN' END AS EncodingCheck;
```

Expected: `UTF8-OK` (é = NCHAR(233) present — accented names decoded, not mangled).

- [ ] **Step 6: Commit**

```bash
git add sql/02-import.sql
git commit -m "feat: import proc reads, stages, and validates collection JSON"
```

---

### Task 3: Import proc — upsert, rebuild, log (`sql/02-import.sql`)

**Files:**
- Modify: `sql/02-import.sql` (replace the block after the `#Clean` INSERT — from the `-- Task 3 replaces` comment through `SELECT COUNT(*) AS StagedRows FROM #Clean;` — with the code below; everything above it is unchanged)

**Interfaces:**
- Consumes: `#Clean` staging shape and error contract from Task 2; Zone 1 tables from Task 1.
- Produces (permanent proc behavior): upserts `Card` keyed `(Name, Subtitle)` and `Printing` keyed `(SetCode, Number)`, rebuilds child tables for staged cards only, writes one `ImportLog` row, and returns it: `(ImportLogId, ImportedAt, StagedRows, CardsInserted, CardsUpdated, PrintingsInserted, PrintingsUpdated)`. Insert/update counters count only genuine changes (a no-op re-import returns all zeros). Never deletes from `Card`/`Printing`; never touches Zone 2.

- [ ] **Step 1: Write the failing test**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "EXEC dbo.usp_ImportCollection; SELECT COUNT(*) AS Cards FROM dbo.Card"`
Expected: `Cards = 0` — proc stages but does not yet write (this is the gap Task 3 closes).

- [ ] **Step 2: Replace the tail of the proc body**

New code (replaces the `-- Task 3 replaces...` comment and the `SELECT COUNT(*)` line, before `END`):

```sql
  ----------------------------------------------------------------
  -- 5. UPSERT Card (canonical text: newest set, Normal variant first)
  ----------------------------------------------------------------
  DECLARE @StagedRows INT = (SELECT COUNT(*) FROM #Clean),
          @CardsInserted INT, @CardsUpdated INT,
          @PrintingsInserted INT, @PrintingsUpdated INT;

  BEGIN TRAN;

  SELECT x.SetCode, x.Number, x.Name, x.Subtitle, x.CardType, x.Aspects, x.Traits,
         x.Arenas, x.Cost, x.Power, x.HP, x.FrontText, x.IsDoubleSided, x.IsUnique,
         x.Keywords, x.VariantType, x.EpicAction, x.BackText
  INTO #Canonical
  FROM (
    SELECT c.*,
           ROW_NUMBER() OVER (
             PARTITION BY c.Name, c.Subtitle
             ORDER BY cs.ReleaseOrder DESC,
                      CASE WHEN c.VariantType = N'Normal' THEN 0 ELSE 1 END,
                      c.Number) AS rn
    FROM #Clean c
    JOIN dbo.CardSet cs ON cs.SetCode = c.SetCode
  ) x
  WHERE x.rn = 1;

  UPDATE tgt SET
    Type = k.CardType, Cost = k.Cost, Power = k.Power, HP = k.HP,
    FrontText = k.FrontText, BackText = k.BackText, EpicAction = k.EpicAction,
    IsUnique = k.IsUnique, IsDoubleSided = k.IsDoubleSided
  FROM dbo.Card tgt
  JOIN #Canonical k ON k.Name = tgt.Name AND k.Subtitle = tgt.Subtitle
  WHERE EXISTS (
    SELECT tgt.Type, tgt.Cost, tgt.Power, tgt.HP, tgt.FrontText, tgt.BackText,
           tgt.EpicAction, tgt.IsUnique, tgt.IsDoubleSided
    EXCEPT
    SELECT k.CardType, k.Cost, k.Power, k.HP, k.FrontText, k.BackText,
           k.EpicAction, k.IsUnique, k.IsDoubleSided
  );
  SET @CardsUpdated = @@ROWCOUNT;

  INSERT dbo.Card (Name, Subtitle, Type, Cost, Power, HP, FrontText, BackText,
                   EpicAction, IsUnique, IsDoubleSided)
  SELECT k.Name, k.Subtitle, k.CardType, k.Cost, k.Power, k.HP, k.FrontText,
         k.BackText, k.EpicAction, k.IsUnique, k.IsDoubleSided
  FROM #Canonical k
  WHERE NOT EXISTS (SELECT 1 FROM dbo.Card c
                    WHERE c.Name = k.Name AND c.Subtitle = k.Subtitle);
  SET @CardsInserted = @@ROWCOUNT;

  SELECT c.CardId, k.Name, k.Subtitle
  INTO #CardMap
  FROM #Canonical k
  JOIN dbo.Card c ON c.Name = k.Name AND c.Subtitle = k.Subtitle;

  ----------------------------------------------------------------
  -- 6. REBUILD child tables for staged cards only (derived data;
  --    cards absent from the file keep theirs)
  ----------------------------------------------------------------
  DELETE ca FROM dbo.CardAspect  ca JOIN #CardMap m ON m.CardId = ca.CardId;
  DELETE ct FROM dbo.CardTrait   ct JOIN #CardMap m ON m.CardId = ct.CardId;
  DELETE ck FROM dbo.CardKeyword ck JOIN #CardMap m ON m.CardId = ck.CardId;
  DELETE cr FROM dbo.CardArena   cr JOIN #CardMap m ON m.CardId = cr.CardId;

  -- "['Aggression', 'Cunning']" -> valid JSON via quote swap (values are
  -- fixed vocabularies; no embedded apostrophes — spec fact 7)
  INSERT dbo.CardAspect (CardId, Aspect, IconCount)
  SELECT m.CardId, j.value, COUNT(*)
  FROM #Canonical k
  JOIN #CardMap m ON m.Name = k.Name AND m.Subtitle = k.Subtitle
  CROSS APPLY OPENJSON(CASE WHEN k.Aspects = N'' THEN N'[]'
                            ELSE REPLACE(k.Aspects, N'''', N'"') END) j
  GROUP BY m.CardId, j.value;

  INSERT dbo.CardTrait (CardId, Trait)
  SELECT DISTINCT m.CardId, j.value
  FROM #Canonical k
  JOIN #CardMap m ON m.Name = k.Name AND m.Subtitle = k.Subtitle
  CROSS APPLY OPENJSON(CASE WHEN k.Traits = N'' THEN N'[]'
                            ELSE REPLACE(k.Traits, N'''', N'"') END) j;

  INSERT dbo.CardKeyword (CardId, Keyword)
  SELECT DISTINCT m.CardId, j.value
  FROM #Canonical k
  JOIN #CardMap m ON m.Name = k.Name AND m.Subtitle = k.Subtitle
  CROSS APPLY OPENJSON(CASE WHEN k.Keywords = N'' THEN N'[]'
                            ELSE REPLACE(k.Keywords, N'''', N'"') END) j;

  INSERT dbo.CardArena (CardId, Arena)
  SELECT DISTINCT m.CardId, j.value
  FROM #Canonical k
  JOIN #CardMap m ON m.Name = k.Name AND m.Subtitle = k.Subtitle
  CROSS APPLY OPENJSON(CASE WHEN k.Arenas = N'' THEN N'[]'
                            ELSE REPLACE(k.Arenas, N'''', N'"') END) j;

  ----------------------------------------------------------------
  -- 7. UPSERT Printing (syncs collection counts)
  ----------------------------------------------------------------
  UPDATE p SET
    CardId = m.CardId, VariantType = c.VariantType,
    Cid = c.Cid, CountOwned = c.CountOwned
  FROM dbo.Printing p
  JOIN #Clean c   ON c.SetCode = p.SetCode AND c.Number = p.Number
  JOIN #CardMap m ON m.Name = c.Name AND m.Subtitle = c.Subtitle
  WHERE EXISTS (
    SELECT p.CardId, p.VariantType, p.Cid, p.CountOwned
    EXCEPT
    SELECT m.CardId, c.VariantType, c.Cid, c.CountOwned
  );
  SET @PrintingsUpdated = @@ROWCOUNT;

  INSERT dbo.Printing (CardId, SetCode, Number, VariantType, Cid, CountOwned)
  SELECT m.CardId, c.SetCode, c.Number, c.VariantType, c.Cid, c.CountOwned
  FROM #Clean c
  JOIN #CardMap m ON m.Name = c.Name AND m.Subtitle = c.Subtitle
  WHERE NOT EXISTS (SELECT 1 FROM dbo.Printing p
                    WHERE p.SetCode = c.SetCode AND p.Number = c.Number);
  SET @PrintingsInserted = @@ROWCOUNT;

  ----------------------------------------------------------------
  -- 8. LOG and return summary
  ----------------------------------------------------------------
  INSERT dbo.ImportLog (StagedRows, CardsInserted, CardsUpdated,
                        PrintingsInserted, PrintingsUpdated)
  VALUES (@StagedRows, @CardsInserted, @CardsUpdated,
          @PrintingsInserted, @PrintingsUpdated);

  COMMIT;

  SELECT TOP (1) ImportLogId, ImportedAt, StagedRows, CardsInserted, CardsUpdated,
         PrintingsInserted, PrintingsUpdated
  FROM dbo.ImportLog ORDER BY ImportLogId DESC;
```

- [ ] **Step 3: Deploy and run the real import**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\02-import.sql`
Then: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "EXEC dbo.usp_ImportCollection"`
Expected: summary row with StagedRows = 5259, CardsInserted = 1315, CardsUpdated = 0, PrintingsInserted = 5259, PrintingsUpdated = 0.

- [ ] **Step 4: Verify table shapes**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT (SELECT COUNT(*) FROM dbo.Card) AS Cards, (SELECT COUNT(*) FROM dbo.Printing) AS Printings, (SELECT COUNT(*) FROM dbo.CardAspect) AS AspectRows; SELECT IconCount FROM dbo.CardAspect ca JOIN dbo.Card c ON c.CardId = ca.CardId WHERE c.Name = N'DJ' AND ca.Aspect = N'Cunning'"`
Expected: Cards = 1315, Printings = 5259, AspectRows > 0; DJ's Cunning IconCount = 2.

- [ ] **Step 5: Verify idempotency**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "EXEC dbo.usp_ImportCollection"`
Expected: StagedRows = 5259, all four insert/update counters = 0.

- [ ] **Step 6: Commit**

```bash
git add sql/02-import.sql
git commit -m "feat: import proc upserts cards and printings, rebuilds attributes, logs"
```

---

### Task 4: Verification script (`sql/verify.sql`)

**Files:**
- Create: `sql/verify.sql`

**Interfaces:**
- Consumes: base tables and `usp_ImportCollection` (runs it twice — idempotency and tag-survival checks). Uses no views (they arrive in later tasks).
- Produces: a rerunnable assertion script; exits non-zero (`-b`) on any failure, prints one `Assertion N passed` line per check.

- [ ] **Step 1: Write `sql/verify.sql`**

```sql
-- Post-import assertions. Rerunnable. Run with sqlcmd -b so a THROW fails the run.
-- Expects the collection JSON at the import proc's default path.
USE SWUCollection;
GO
SET NOCOUNT ON;

-- 1. Every staged row from the most recent import exists as a printing
DECLARE @printings INT = (SELECT COUNT(*) FROM dbo.Printing),
        @staged INT = (SELECT TOP (1) StagedRows FROM dbo.ImportLog
                       ORDER BY ImportLogId DESC);
IF @staged IS NULL OR @printings < @staged
  THROW 50101, 'Assertion 1 FAILED: fewer printings than last import staged.', 1;
PRINT CONCAT(N'Assertion 1 passed: ', @printings, N' printings >= ', @staged, N' staged');

-- 2. Variant collapse: Grogu (Charming Companion) = 1 card, 3 printings, 1 owned
IF NOT EXISTS (
  SELECT 1 FROM dbo.Card c
  WHERE c.Name = N'Grogu' AND c.Subtitle = N'Charming Companion'
    AND (SELECT COUNT(*)          FROM dbo.Printing p WHERE p.CardId = c.CardId) = 3
    AND (SELECT SUM(p.CountOwned) FROM dbo.Printing p WHERE p.CardId = c.CardId) = 1)
  THROW 50102, 'Assertion 2 FAILED: Grogu variant collapse wrong.', 1;
PRINT N'Assertion 2 passed: Grogu = 1 card, 3 printings, 1 owned';

-- 3. Cross-set pooling: Grassroots Resistance spans ASH+SEC, 14 owned total
IF NOT EXISTS (
  SELECT 1 FROM dbo.Card c
  WHERE c.Name = N'Grassroots Resistance'
    AND (SELECT SUM(p.CountOwned) FROM dbo.Printing p WHERE p.CardId = c.CardId) = 14
    AND EXISTS (SELECT 1 FROM dbo.Printing p WHERE p.CardId = c.CardId AND p.SetCode = 'ASH')
    AND EXISTS (SELECT 1 FROM dbo.Printing p WHERE p.CardId = c.CardId AND p.SetCode = 'SEC'))
  THROW 50103, 'Assertion 3 FAILED: Grassroots Resistance cross-set pooling wrong.', 1;
PRINT N'Assertion 3 passed: Grassroots Resistance pools ASH+SEC = 14 owned';

-- 4. Doubled aspect icons: DJ (Need a Lift?) = Cunning x2
IF NOT EXISTS (
  SELECT 1 FROM dbo.CardAspect ca
  JOIN dbo.Card c ON c.CardId = ca.CardId
  WHERE c.Name = N'DJ' AND c.Subtitle = N'Need a Lift?'
    AND ca.Aspect = N'Cunning' AND ca.IconCount = 2)
  THROW 50104, 'Assertion 4 FAILED: DJ doubled Cunning icon not recorded.', 1;
PRINT N'Assertion 4 passed: DJ = Cunning x2';

-- 5. Encoding: accented card names decoded correctly (e.g. Sabé)
IF NOT EXISTS (SELECT 1 FROM dbo.Card WHERE Name LIKE N'Sab' + NCHAR(233) + N'%')
  THROW 50105, 'Assertion 5 FAILED: no card name contains é — UTF-8 decode broken.', 1;
PRINT N'Assertion 5 passed: accented names intact';
GO

-- 6 + 7. Tag survival and idempotency: tag a card, re-import, expect the tag
-- to survive and the import to report zero changes.
DECLARE @cardId INT = (SELECT CardId FROM dbo.Card
                       WHERE Name = N'Grogu' AND Subtitle = N'Charming Companion');
-- Unconditional cleanup in case a previous verify run died mid-flight
DELETE ct FROM dbo.CardTag ct
JOIN dbo.Tag t ON t.TagId = ct.TagId WHERE t.Name = N'__verify_tag';
DELETE dbo.Tag WHERE Name = N'__verify_tag';
INSERT dbo.Tag (Name) VALUES (N'__verify_tag');
DECLARE @tagId INT = SCOPE_IDENTITY();
INSERT dbo.CardTag (CardId, TagId) VALUES (@cardId, @tagId);

EXEC dbo.usp_ImportCollection;

DECLARE @ci INT, @cu INT, @pi INT, @pu INT;
SELECT TOP (1) @ci = CardsInserted, @cu = CardsUpdated,
               @pi = PrintingsInserted, @pu = PrintingsUpdated
FROM dbo.ImportLog ORDER BY ImportLogId DESC;
IF @ci <> 0 OR @cu <> 0 OR @pi <> 0 OR @pu <> 0
  THROW 50106, 'Assertion 6 FAILED: re-import was not idempotent (nonzero changes).', 1;
PRINT N'Assertion 6 passed: re-import reports zero card/printing changes';

IF NOT EXISTS (SELECT 1 FROM dbo.CardTag WHERE CardId = @cardId AND TagId = @tagId)
  THROW 50107, 'Assertion 7 FAILED: tag did not survive re-import.', 1;
DELETE dbo.CardTag WHERE TagId = @tagId;
DELETE dbo.Tag     WHERE TagId = @tagId;
PRINT N'Assertion 7 passed: tags survive re-import';
GO
PRINT N'All assertions passed.';
```

- [ ] **Step 2: Run it**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\verify.sql`
Expected: PASS — seven `Assertion N passed` lines, then `All assertions passed.` (the embedded `EXEC usp_ImportCollection` also prints one all-zero summary row). Exit code 0.

- [ ] **Step 3: Commit**

```bash
git add sql/verify.sql
git commit -m "test: post-import verification assertions"
```

---

### Task 5: Card browse view (`sql/03-views.sql` — `vCard`)

**Files:**
- Create: `sql/03-views.sql`

**Interfaces:**
- Consumes: Zone 1 + Zone 2 tables.
- Produces: `dbo.vCard` — one row per logical card, columns: `CardId, Name, Subtitle, Type, Cost, Power, HP, Aspects, Traits, Keywords, Arenas, Tags, TotalOwned, PlayableCopies, IsUnique, IsDoubleSided, FrontText, BackText, EpicAction`. Multi-value columns are alphabetized comma-joined strings; doubled aspect icons render as `Cunning x2`; `Tags`/other aggregates are NULL when empty; `TotalOwned`/`PlayableCopies` are never NULL. Tasks 6–7 build on this exact column list.

- [ ] **Step 1: Write the failing test**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT TOP 1 * FROM dbo.vCard"`
Expected: FAIL — "Invalid object name 'dbo.vCard'".

- [ ] **Step 2: Write `sql/03-views.sql`**

```sql
USE SWUCollection;
GO
-- One row per logical card; the daily-driver browse view.
CREATE OR ALTER VIEW dbo.vCard AS
SELECT
  c.CardId, c.Name, c.Subtitle, c.Type, c.Cost, c.Power, c.HP,
  asp.Aspects, tr.Traits, kw.Keywords, ar.Arenas, tg.Tags,
  ISNULL(own.TotalOwned, 0) AS TotalOwned,
  CASE WHEN ISNULL(own.TotalOwned, 0) > 3 THEN 3
       ELSE ISNULL(own.TotalOwned, 0) END AS PlayableCopies,
  c.IsUnique, c.IsDoubleSided, c.FrontText, c.BackText, c.EpicAction
FROM dbo.Card c
OUTER APPLY (SELECT STRING_AGG(CASE WHEN a.IconCount > 1
                                    THEN CONCAT(a.Aspect, N' x', a.IconCount)
                                    ELSE a.Aspect END, N', ')
                    WITHIN GROUP (ORDER BY a.Aspect) AS Aspects
             FROM dbo.CardAspect a WHERE a.CardId = c.CardId) asp
OUTER APPLY (SELECT STRING_AGG(t.Trait, N', ') WITHIN GROUP (ORDER BY t.Trait) AS Traits
             FROM dbo.CardTrait t WHERE t.CardId = c.CardId) tr
OUTER APPLY (SELECT STRING_AGG(k.Keyword, N', ') WITHIN GROUP (ORDER BY k.Keyword) AS Keywords
             FROM dbo.CardKeyword k WHERE k.CardId = c.CardId) kw
OUTER APPLY (SELECT STRING_AGG(r.Arena, N', ') WITHIN GROUP (ORDER BY r.Arena) AS Arenas
             FROM dbo.CardArena r WHERE r.CardId = c.CardId) ar
OUTER APPLY (SELECT STRING_AGG(t.Name, N', ') WITHIN GROUP (ORDER BY t.Name) AS Tags
             FROM dbo.CardTag ct JOIN dbo.Tag t ON t.TagId = ct.TagId
             WHERE ct.CardId = c.CardId) tg
OUTER APPLY (SELECT SUM(p.CountOwned) AS TotalOwned
             FROM dbo.Printing p WHERE p.CardId = c.CardId) own;
GO
```

- [ ] **Step 3: Deploy and verify known rows**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\03-views.sql`
Then: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT Name, Aspects, TotalOwned, PlayableCopies FROM dbo.vCard WHERE (Name = N'Grogu' AND Subtitle = N'Charming Companion') OR Name = N'DJ' OR Name = N'Grassroots Resistance' ORDER BY Name"`
Expected: DJ → Aspects `Cunning x2`; Grassroots Resistance → TotalOwned 14, PlayableCopies 3; Grogu → Aspects `Cunning, Heroism`, TotalOwned 1, PlayableCopies 1.

- [ ] **Step 4: Verify row count matches Card**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT (SELECT COUNT(*) FROM dbo.vCard) AS ViewRows, (SELECT COUNT(*) FROM dbo.Card) AS CardRows"`
Expected: both 1315.

- [ ] **Step 5: Commit**

```bash
git add sql/03-views.sql
git commit -m "feat: vCard browse view with aggregated attributes and ownership"
```

---

### Task 6: Brewing function (`sql/03-views.sql` — `fn_CardsForDeck`)

**Files:**
- Modify: `sql/03-views.sql` (append)

**Interfaces:**
- Consumes: `vCard` (Task 5 column list), `CardAspect`.
- Produces: `dbo.fn_CardsForDeck(@LeaderCardId INT, @BaseCardId INT)` — inline TVF returning all `vCard` columns plus `MissingIcons INT` and `AspectPenalty INT` (= MissingIcons × 2) for every main-deck card (`Type IN (Unit, Event, Upgrade)`), owned or not. Task 7's deck views join this by `CardId`.
- Design note: the spec phrases this as returning "every owned card"; it returns all main-deck cards with `TotalOwned` exposed so Task 7's deck views can also analyze unowned deck entries. Brewing queries add `WHERE TotalOwned > 0` — same use, wider reuse.

- [ ] **Step 1: Write the failing test**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT TOP 1 * FROM dbo.fn_CardsForDeck(1, 2)"`
Expected: FAIL — "Invalid object name 'dbo.fn_CardsForDeck'".

- [ ] **Step 2: Append to `sql/03-views.sql`**

```sql
-- All main-deck cards with off-aspect cost for a given leader + base.
-- Aspect pool = union of leader and base icons; each card icon beyond the
-- pool costs +2 resources (Comp Rules aspect penalty).
CREATE OR ALTER FUNCTION dbo.fn_CardsForDeck (@LeaderCardId INT, @BaseCardId INT)
RETURNS TABLE
AS RETURN
WITH pool AS (
  SELECT ca.Aspect, SUM(ca.IconCount) AS Icons
  FROM dbo.CardAspect ca
  WHERE ca.CardId IN (@LeaderCardId, @BaseCardId)
  GROUP BY ca.Aspect
),
missing AS (
  SELECT ca.CardId,
         SUM(CASE WHEN ca.IconCount > ISNULL(p.Icons, 0)
                  THEN ca.IconCount - ISNULL(p.Icons, 0) ELSE 0 END) AS MissingIcons
  FROM dbo.CardAspect ca
  LEFT JOIN pool p ON p.Aspect = ca.Aspect
  GROUP BY ca.CardId
)
SELECT v.*,
       ISNULL(m.MissingIcons, 0)     AS MissingIcons,
       ISNULL(m.MissingIcons, 0) * 2 AS AspectPenalty
FROM dbo.vCard v
LEFT JOIN missing m ON m.CardId = v.CardId
WHERE v.Type IN (N'Unit', N'Event', N'Upgrade');
GO
```

- [ ] **Step 3: Deploy and verify with Fennec Shand + Ancient Henge**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\03-views.sql`
Then (leader Fennec Shand ASH/2 = Aggression+Cunning; base Ancient Henge ASH/287 = Aggression; pool = Aggression 2, Cunning 1):
`sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "DECLARE @l INT = (SELECT CardId FROM dbo.Printing WHERE SetCode='ASH' AND Number=2), @b INT = (SELECT CardId FROM dbo.Printing WHERE SetCode='ASH' AND Number=287); SELECT MissingIcons, AspectPenalty FROM dbo.fn_CardsForDeck(@l, @b) WHERE Name = N'DJ'; SELECT COUNT(*) AS OnAspect FROM dbo.fn_CardsForDeck(@l, @b) WHERE MissingIcons = 0; SELECT COUNT(*) AS NonMainDeck FROM dbo.fn_CardsForDeck(@l, @b) WHERE Type IN (N'Leader', N'Base')"`
Expected: DJ → MissingIcons 1 (Cunning×2 vs pool's 1), AspectPenalty 2; OnAspect > 0; NonMainDeck = 0.

- [ ] **Step 4: Commit**

```bash
git add sql/03-views.sql
git commit -m "feat: fn_CardsForDeck computes aspect penalties for a leader/base pair"
```

---

### Task 7: Deck analysis views (`sql/03-views.sql` — `vDeckSummary`, `vDeckProblems`, `vDeckCurve`, `vDeckTags`)

**Files:**
- Modify: `sql/03-views.sql` (append)

**Interfaces:**
- Consumes: `vCard`, `fn_CardsForDeck`, `Deck`, `DeckCard`, `CardTag`, `Tag`.
- Produces:
  - `dbo.vDeckSummary(DeckId, DeckName, LeaderName, BaseName, MainDeckCount, MinDeckMet, LeaderTypeOk, BaseTypeOk, ShortfallCards, OffAspectIcons)`
  - `dbo.vDeckProblems(DeckId, DeckName, ProblemType, CardName, Detail)` — ProblemType ∈ LeaderType, BaseType, MinDeck, Shortfall, OffAspect, NotMainDeck; empty per deck = legal, buildable, fully on-aspect
  - `dbo.vDeckCurve(DeckId, DeckName, Cost, Type, Cards)`
  - `dbo.vDeckTags(DeckId, DeckName, Tag, Cards)`

- [ ] **Step 1: Write the failing test**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT TOP 1 * FROM dbo.vDeckSummary"`
Expected: FAIL — "Invalid object name 'dbo.vDeckSummary'".

- [ ] **Step 2: Append to `sql/03-views.sql`**

```sql
-- Deck-level rollup: size, legality flags, ownership and aspect totals.
CREATE OR ALTER VIEW dbo.vDeckSummary AS
SELECT
  d.DeckId, d.Name AS DeckName,
  lc.Name AS LeaderName, bc.Name AS BaseName,
  ISNULL(mc.MainDeckCount, 0) AS MainDeckCount,
  CASE WHEN ISNULL(mc.MainDeckCount, 0) >= 50 THEN 1 ELSE 0 END AS MinDeckMet,
  CASE WHEN lc.Type = N'Leader' THEN 1 ELSE 0 END AS LeaderTypeOk,
  CASE WHEN bc.Type = N'Base'   THEN 1 ELSE 0 END AS BaseTypeOk,
  ISNULL(sh.ShortfallCards, 0) AS ShortfallCards,
  ISNULL(oa.OffAspectIcons, 0) AS OffAspectIcons
FROM dbo.Deck d
JOIN dbo.Card lc ON lc.CardId = d.LeaderCardId
JOIN dbo.Card bc ON bc.CardId = d.BaseCardId
OUTER APPLY (SELECT SUM(dc.Quantity) AS MainDeckCount
             FROM dbo.DeckCard dc WHERE dc.DeckId = d.DeckId) mc
OUTER APPLY (SELECT COUNT(*) AS ShortfallCards
             FROM dbo.DeckCard dc
             JOIN dbo.vCard v ON v.CardId = dc.CardId
             WHERE dc.DeckId = d.DeckId AND dc.Quantity > v.TotalOwned) sh
OUTER APPLY (SELECT SUM(f.MissingIcons * dc.Quantity) AS OffAspectIcons
             FROM dbo.DeckCard dc
             JOIN dbo.fn_CardsForDeck(d.LeaderCardId, d.BaseCardId) f
               ON f.CardId = dc.CardId
             WHERE dc.DeckId = d.DeckId) oa;
GO
-- One row per concrete issue; empty per deck = legal, buildable, on-aspect.
CREATE OR ALTER VIEW dbo.vDeckProblems AS
SELECT d.DeckId, d.Name AS DeckName, N'LeaderType' AS ProblemType,
       c.Name AS CardName, CONCAT(N'Leader slot holds a ', c.Type) AS Detail
FROM dbo.Deck d JOIN dbo.Card c ON c.CardId = d.LeaderCardId
WHERE c.Type <> N'Leader'
UNION ALL
SELECT d.DeckId, d.Name, N'BaseType', c.Name, CONCAT(N'Base slot holds a ', c.Type)
FROM dbo.Deck d JOIN dbo.Card c ON c.CardId = d.BaseCardId
WHERE c.Type <> N'Base'
UNION ALL
SELECT s.DeckId, s.DeckName, N'MinDeck', CAST(NULL AS NVARCHAR(200)),
       CONCAT(N'Main deck has ', s.MainDeckCount, N' cards; minimum is 50')
FROM dbo.vDeckSummary s
WHERE s.MinDeckMet = 0
UNION ALL
SELECT d.DeckId, d.Name, N'Shortfall', v.Name,
       CONCAT(N'Need ', dc.Quantity, N', own ', v.TotalOwned)
FROM dbo.Deck d
JOIN dbo.DeckCard dc ON dc.DeckId = d.DeckId
JOIN dbo.vCard v ON v.CardId = dc.CardId
WHERE dc.Quantity > v.TotalOwned
UNION ALL
SELECT d.DeckId, d.Name, N'OffAspect', f.Name,
       CONCAT(N'Off-aspect by ', f.MissingIcons, N' icon(s); +',
              f.AspectPenalty, N' resources to play')
FROM dbo.Deck d
JOIN dbo.DeckCard dc ON dc.DeckId = d.DeckId
JOIN dbo.fn_CardsForDeck(d.LeaderCardId, d.BaseCardId) f ON f.CardId = dc.CardId
WHERE f.MissingIcons > 0
UNION ALL
SELECT d.DeckId, d.Name, N'NotMainDeck', c.Name,
       CONCAT(c.Type, N' cards cannot be in the main deck')
FROM dbo.Deck d
JOIN dbo.DeckCard dc ON dc.DeckId = d.DeckId
JOIN dbo.Card c ON c.CardId = dc.CardId
WHERE c.Type IN (N'Leader', N'Base');
GO
-- Cost curve per deck, split by card type.
CREATE OR ALTER VIEW dbo.vDeckCurve AS
SELECT d.DeckId, d.Name AS DeckName, c.Cost, c.Type, SUM(dc.Quantity) AS Cards
FROM dbo.Deck d
JOIN dbo.DeckCard dc ON dc.DeckId = d.DeckId
JOIN dbo.Card c ON c.CardId = dc.CardId
GROUP BY d.DeckId, d.Name, c.Cost, c.Type;
GO
-- Tag distribution per deck — the archetype-shape payoff of tagging.
CREATE OR ALTER VIEW dbo.vDeckTags AS
SELECT d.DeckId, d.Name AS DeckName, t.Name AS Tag, SUM(dc.Quantity) AS Cards
FROM dbo.Deck d
JOIN dbo.DeckCard dc ON dc.DeckId = d.DeckId
JOIN dbo.CardTag ct ON ct.CardId = dc.CardId
JOIN dbo.Tag t ON t.TagId = ct.TagId
GROUP BY d.DeckId, d.Name, t.Name;
GO
```

- [ ] **Step 3: Deploy**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\03-views.sql`
Expected: succeeds.

- [ ] **Step 4: Run the rolled-back deck smoke test**

Save the block below to the scratchpad as `deck-smoke.sql` (it is a test, not a repo deliverable) and run `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i <scratchpad>\deck-smoke.sql`:

```sql
-- Deck-view smoke test. Everything rolls back; the database is unchanged.
USE SWUCollection;
SET NOCOUNT ON;
BEGIN TRAN;

DECLARE @leader INT = (SELECT CardId FROM dbo.Printing WHERE SetCode = 'ASH' AND Number = 2),    -- Fennec Shand (Aggression, Cunning)
        @base   INT = (SELECT CardId FROM dbo.Printing WHERE SetCode = 'ASH' AND Number = 287),  -- Ancient Henge (Aggression)
        @grassroots INT = (SELECT CardId FROM dbo.Card WHERE Name = N'Grassroots Resistance'),
        @dj     INT = (SELECT CardId FROM dbo.Card WHERE Name = N'DJ' AND Subtitle = N'Need a Lift?'),
        @unowned INT = (SELECT TOP (1) v.CardId FROM dbo.vCard v
                        WHERE v.TotalOwned = 0 AND v.Type = N'Unit' ORDER BY v.CardId);

INSERT dbo.Tag (Name) VALUES (N'__smoke_tag');
DECLARE @tagId INT = SCOPE_IDENTITY();
INSERT dbo.CardTag (CardId, TagId) VALUES (@grassroots, @tagId);

INSERT dbo.Deck (Name, LeaderCardId, BaseCardId) VALUES (N'__smoke_deck', @leader, @base);
DECLARE @deckId INT = SCOPE_IDENTITY();
INSERT dbo.DeckCard (DeckId, CardId, Quantity)
VALUES (@deckId, @grassroots, 3), (@deckId, @dj, 1), (@deckId, @unowned, 1);

-- vDeckSummary: 5 cards, below minimum, slots typed correctly, 1 shortfall,
-- DJ contributes exactly 1 off-aspect icon (Cunning x2 vs pool Cunning 1).
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckSummary
               WHERE DeckId = @deckId AND MainDeckCount = 5 AND MinDeckMet = 0
                 AND LeaderTypeOk = 1 AND BaseTypeOk = 1 AND ShortfallCards = 1)
  THROW 50201, 'Smoke FAILED: vDeckSummary shape wrong.', 1;
PRINT N'Smoke 1 passed: vDeckSummary';

-- vDeckProblems: MinDeck + Shortfall rows must exist; DJ appears as OffAspect
-- only if Grassroots/unowned aspects also allow — assert the two known rows.
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckProblems WHERE DeckId = @deckId AND ProblemType = N'MinDeck')
  THROW 50202, 'Smoke FAILED: MinDeck problem missing.', 1;
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckProblems
               WHERE DeckId = @deckId AND ProblemType = N'Shortfall' AND Detail = N'Need 1, own 0')
  THROW 50203, 'Smoke FAILED: Shortfall problem missing.', 1;
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckProblems
               WHERE DeckId = @deckId AND ProblemType = N'OffAspect' AND CardName = N'DJ'
                 AND Detail = N'Off-aspect by 1 icon(s); +2 resources to play')
  THROW 50204, 'Smoke FAILED: DJ OffAspect problem missing.', 1;
PRINT N'Smoke 2 passed: vDeckProblems';

-- vDeckCurve: rows exist and quantities sum to 5
IF (SELECT SUM(Cards) FROM dbo.vDeckCurve WHERE DeckId = @deckId) <> 5
  THROW 50205, 'Smoke FAILED: vDeckCurve quantities wrong.', 1;
PRINT N'Smoke 3 passed: vDeckCurve';

-- vDeckTags: the smoke tag counts Grassroots x3
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckTags
               WHERE DeckId = @deckId AND Tag = N'__smoke_tag' AND Cards = 3)
  THROW 50206, 'Smoke FAILED: vDeckTags wrong.', 1;
PRINT N'Smoke 4 passed: vDeckTags';

-- Wrong-type slots: point the base slot at a Unit; BaseType problem appears
UPDATE dbo.Deck SET BaseCardId = @dj WHERE DeckId = @deckId;
IF NOT EXISTS (SELECT 1 FROM dbo.vDeckProblems
               WHERE DeckId = @deckId AND ProblemType = N'BaseType')
  THROW 50207, 'Smoke FAILED: BaseType problem missing.', 1;
PRINT N'Smoke 5 passed: wrong-type base detected';

ROLLBACK;
PRINT N'Deck smoke test passed (all changes rolled back).';
```

Expected: five `Smoke N passed` lines and the rollback message. Afterwards confirm cleanliness: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -Q "SELECT COUNT(*) AS Decks FROM dbo.Deck; SELECT COUNT(*) AS Tags FROM dbo.Tag"` → both 0.

- [ ] **Step 5: Run the full verification suite one last time**

Run: `sqlcmd -S ".\SQL2K25" -E -b -d SWUCollection -i sql\verify.sql`
Expected: all seven assertions pass (views did not disturb import behavior).

- [ ] **Step 6: Commit**

```bash
git add sql/03-views.sql
git commit -m "feat: deck analysis views (summary, problems, curve, tags)"
```
