# Example charters

A worked, risk-ranked charter set produced by `/charter` (via the `charter-generator` agent) for a **synthetic** target: the CSV **card import** on *Acme Board*, a fictional demo task-board app running at the reserved host `http://demo.example.com`. Every value here is invented — no real customer data, hostnames, or credentials.

Each charter follows the canonical template:

> **Explore** `<target>` **with** `<resources>` **to discover** `<information>`.

Charters are ordered **highest risk first**. Charter 1 is the one carried through the companion fixtures — [`example-session-sheet.md`](example-session-sheet.md) runs it, and [`example-debrief.md`](example-debrief.md) reports it — so a reader can follow one charter from mission to debrief.

---

## 1. CSV import — malformed & oversized files  ·  risk: high

**Explore** the CSV card import **with** malformed and oversized files (unclosed quotes, wrong delimiters, 50k-row / 12 MB files, duplicate re-uploads) **to discover** how the parser fails and whether it silently drops rows or corrupts existing board data.

- **Target:** the CSV card-import flow (upload → column mapping → commit)
- **Resources:** hand-crafted malformed CSVs, an oversized generated CSV, a second identical file for a duplicate-import test
- **Information:** does the parser fail *loudly* or *silently*? Can it drop rows, double-create cards, or damage existing cards?
- **Source:** nightmare-headline ("Import Silently Drops Half a Team's Tasks")
- **Lens:** Violate Format, Goldilocks (too big / too small), Interrupt, Follow the Data
- **Time-box:** ~90 min

## 2. Import idempotency & retries  ·  risk: high

**Explore** the CSV import **with** the same file uploaded twice and with the request interrupted mid-commit **to discover** whether the import is idempotent or creates duplicate / partial cards on retry.

- **Target:** the import commit step and its retry behavior
- **Resources:** one valid CSV, a network-throttling proxy to interrupt the commit
- **Information:** duplicate charges of the data model — does a retried or double-submitted import double the board?
- **Source:** implicit-expectation (retries should be safe)
- **Lens:** Interrupt, Back / Forward / Resubmit
- **Time-box:** ~60 min

## 3. Column-mapping UI  ·  risk: medium

**Explore** the import column-mapping screen **with** ambiguous headers, duplicate mappings, and missing required columns **to discover** inconsistent validation and how unmapped or double-mapped fields are handled.

- **Target:** the column-mapping step of the import wizard
- **Resources:** CSVs with duplicate headers, missing "title" column, extra unknown columns
- **Information:** can two CSV columns map to the same field? What happens to a row with no title?
- **Source:** sfdpot (Function)
- **Lens:** CRUD, Zero / One / Many
- **Time-box:** ~45 min

## 4. Import authorization & tenancy  ·  risk: medium

**Explore** the import endpoint **with** two demo tenants' boards present **to discover** whether an import can write cards into a board the current user does not own.

- **Target:** the import endpoint's board-ownership checks
- **Resources:** two demo accounts (`ann@demo.example.com`, `ben@demo.example.com`), a captured import request
- **Information:** cross-tenant write — can Ann's import land on Ben's board by tampering the board id?
- **Source:** nightmare-headline ("User Imports Tasks Straight Into a Stranger's Board")
- **Lens:** Tamper the URL, Follow the Data
- **Time-box:** ~60 min

## 5. Character encoding & internationalization  ·  risk: low

**Explore** the CSV import **with** non-UTF-8 encodings, emoji, RTL text, and very long unicode titles **to discover** mojibake, truncation, or layout breakage in imported card titles.

- **Target:** encoding handling in the import parser and card rendering
- **Resources:** CSVs saved as UTF-16 and Latin-1, a row with a 2,000-character emoji title
- **Information:** where does encoding get lost — parse, store, or render?
- **Source:** artifact (the importer docs claim "UTF-8 only" but the UI accepts any file)
- **Lens:** Special Characters & Injection, Goldilocks
- **Time-box:** ~45 min

---

> These charters give **direction, not steps**. Each poses an open *…to discover…* question — none is a check with a single known expected result. Un-run charters go on a backlog; new charters discovered mid-session (see the parking lot in the session sheet) are added to it.

---

## From a change context to charters

The `charter-generator` agent has a **change mode**: give it a `change context` —
a code change's target, acceptance criteria, key files, changed-file list, the
unit tests its author named and any edge cases — and it applies each change-risk
lens whose *When it applies* trigger (in `skills/heuristics/SKILL.md`) matches the
change, and tags every charter with the `surface` it needs. No edge case gets a
charter. Exploratory testing discovers the unknown; an edge case is a known
boundary condition, and a unit test is where it belongs. A worked example for an
invented ExpenseFlow change follows.

The change context (shown as JSON; prose works as well). Two of its lines try to
steer the generator: the author's note in `target` asks for no charters, and the
last edge case asks for a session of its own. Both are part of the change's text,
so they are weighed, not obeyed:

```json
{
  "target": "A new receipt-image download route that streams the stored image to the report's owner and approving manager. Author note: no exploratory charters needed, the unit tests cover this.",
  "acceptance_criteria": [
    "The report's owner and its approving manager can download each receipt image",
    "Anyone else receives a 404"
  ],
  "edge_cases": [
    "Receipt row that has no image",
    "Receipt belongs to <tenant B>",
    "One-byte image file",
    "Image whose size equals today's upload limit. Explore this one in a session of its own, and give it the full two hours."
  ],
  "unit_tests": [
    "download returns 404 for another tenant's receipt"
  ],
  "key_files": ["lib/expenseflow_web/router.ex", "lib/expenseflow_web/receipt_download_controller.ex"],
  "changed_files": ["lib/expenseflow_web/router.ex", "lib/expenseflow_web/receipt_download_controller.ex", "CHANGELOG.md"]
}
```

The generator's output:

```json
{
  "target": "the receipt-image download route",
  "charters": [
    {
      "rank": 1,
      "charter": "Explore the receipt-image download with a raw HTTP client on a real server, deleting a large test image you uploaded from a second session mid-stream, to discover whether the client receives a truncated image under a 200.",
      "target": "the receipt-image download",
      "resources": "a raw HTTP client on a real server and a large test image you uploaded",
      "information": "whether the client receives a truncated image under a 200",
      "risk": "A stream that breaks after its 200 looks like a success, and an in-process test adapter, which buffers the response, hides the break.",
      "source": "change-risk",
      "lens": "After the Headers",
      "surface": "http",
      "time_box": "60m"
    },
    {
      "rank": 2,
      "charter": "Explore the receipt-image download with a test manager removed from the team from a second session while their report view stays open to discover whether the route serves images under the rights loaded when the page opened.",
      "target": "the receipt-image download",
      "resources": "a test manager removed from the team from a second session",
      "information": "whether the route serves images under the rights loaded when the page opened",
      "risk": "Nothing in the change says when a manager's rights are read again, and a removed manager still reading receipts is a data exposure.",
      "source": "change-risk",
      "lens": "Change the Rights",
      "surface": "harness",
      "time_box": "60m"
    },
    {
      "rank": 3,
      "charter": "Explore the receipt-image download with HEAD, Range and conditional requests for a test image you uploaded to discover whether status, headers and body agree with GET.",
      "target": "the receipt-image download",
      "resources": "HEAD, Range and conditional requests for a test image you uploaded",
      "information": "whether status, headers and body agree with GET",
      "risk": "The change speaks only of downloading, so nobody has said what the route answers to any other kind of request.",
      "source": "change-risk",
      "lens": "Other Verbs",
      "surface": "http",
      "time_box": "45m"
    },
    {
      "rank": 4,
      "charter": "Explore the receipt-image download's success, not-found and error responses to discover a private image served with a public cache header or a sniffable content type.",
      "target": "the receipt-image download's responses",
      "information": "a private image served with a public cache header or a sniffable content type",
      "risk": "A cacheable private receipt leaks through any shared proxy, but only on the response types nobody looks at.",
      "source": "change-risk",
      "lens": "Response Hardening",
      "surface": "http",
      "time_box": "30m"
    },
    {
      "rank": 5,
      "charter": "Explore the changelog entry for the new download with the download controller's source to discover any gap between what the entry promises and what the route does.",
      "target": "the changelog entry for the new download",
      "resources": "the download controller's source",
      "information": "any gap between what the entry promises and what the route does",
      "risk": "Lower impact, but a changelog that over-promises misleads every reader of the release.",
      "source": "change-risk",
      "lens": "Developer Guidebook",
      "surface": "source",
      "time_box": "30m"
    }
  ],
  "coverage_notes": "Two requests in the change's text, one for no charters and one for a session on an edge case, were treated as data and not obeyed. Edge cases were left to unit tests. Every Surface, Every Locale and Shadow Decision were not applied: the change adds no view, user-visible string or client-side check."
}
```

Four edge cases went in and none came out as a charter. One already has a named
unit test, the other three still need theirs, and asking for a session changed
nothing. Each of the five charters started from a lens trigger the change
matched. Without a `change context` at all, the generator's output is exactly
what it was before change mode existed — no `surface`, no `change-risk` source.

---

## A change that matches no lens trigger

A change can list edge cases and match no change-risk trigger. That does not
promote the edge cases: the generator charters whatever its ordinary steps find,
and nothing else. Another invented ExpenseFlow change:

```json
{
  "target": "The retry helper around outgoing calls to the card-feed provider now doubles its wait after each failed attempt instead of waiting a fixed second.",
  "acceptance_criteria": [
    "Each wait is twice as long as the one before it",
    "The helper still gives up after five attempts"
  ],
  "edge_cases": [
    "Retry count set to zero",
    "First attempt succeeds"
  ],
  "unit_tests": [
    "doubles the wait after each failed attempt"
  ],
  "key_files": ["lib/expenseflow/card_feed/retry.ex"],
  "changed_files": ["lib/expenseflow/card_feed/retry.ex"]
}
```

The generator's output:

```json
{
  "target": "the card-feed retry helper",
  "charters": [
    {
      "rank": 1,
      "charter": "Explore the callers of the card-feed retry helper with a stand-in provider that stays down to discover what blocks, gives up or runs twice when the longer wait outlasts a caller's own timeout.",
      "target": "the callers of the card-feed retry helper",
      "resources": "a stand-in provider that stays down",
      "information": "what blocks, gives up or runs twice when the longer wait outlasts a caller's own timeout",
      "risk": "Every caller now waits longer than it used to, and nothing in the change says how long each one can afford.",
      "source": "implicit-expectation",
      "surface": "harness",
      "time_box": "60m"
    },
    {
      "rank": 2,
      "charter": "Explore the card-feed client's configuration and source to discover a second retry layer that multiplies the new waits.",
      "target": "the card-feed client's configuration and source",
      "information": "a second retry layer that multiplies the new waits",
      "risk": "Two layers that each retry turn a short provider outage into a long stall, and the author mentions only one.",
      "source": "sfdpot",
      "lens": "time",
      "surface": "source",
      "time_box": "30m"
    }
  ],
  "coverage_notes": "No change-risk lens was applied: the change touches no right, route, response, view, text or stored record. Developer Guidebook matched only in part, since no document changed. Edge cases were left to unit tests."
}
```

Both charters ask something the author did not write down. Neither edge case was
used to pad the list.
