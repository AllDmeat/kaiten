# Feature Specification: Kaiten CLI

**Feature Branch**: `002-kaiten-cli`
**Created**: 2026-02-16
**Status**: Draft
**Input**: User description: "An executable target — a thin wrapper over the SDK with no logic, forwards commands to the SDK"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - CLI Access to Kaiten (Priority: P1)

A DevOps engineer or developer uses the CLI to access Kaiten data
without writing code. The CLI is a thin wrapper over the SDK — it
parses the `--config` argument and the config file, assembles a unified set
of parameters, and passes them to the SDK. No business logic.

**Why this priority**: The sole purpose of this feature is to
provide CLI access to the SDK.

**Independent Test**: Run the binary with `--config`
and a subcommand (e.g. `list-spaces`). Structured output in
stdout confirms it works.

**Acceptance Scenarios**:

1. **Given** a valid `--config` file path, **When** the
   user runs a subcommand (e.g. `list-spaces`), **Then** the
   CLI outputs structured data to stdout.
2. **Given** a valid config file exists at
   `~/.config/kaiten/config.json`, **When** the user runs
   a subcommand without `--config`, **Then** the CLI reads parameters
   from the config file.
3. **Given** both default and custom config files exist with different values,
   **When** the user specifies `--config`, **Then** the specified config path
   takes priority over the default config path.
4. **Given** neither the environment nor the selected config file provide a
   required parameter, **When** the user runs a subcommand, **Then** the
   CLI exits with a clear error message indicating which parameter
   is missing and where it can be set (environment variable or config file).
4a. **Given** `KAITEN_URL` and `KAITEN_TOKEN` are set and no config file
   exists, **When** the user runs a subcommand, **Then** the CLI uses the
   environment values without error.
4b. **Given** an environment variable and the config file both provide the
   same parameter with different values, **When** the user runs a subcommand,
   **Then** the environment value wins for that parameter.
4c. **Given** the config file provides only `url` and `KAITEN_TOKEN` is set,
   **When** the user runs a subcommand, **Then** both parameters resolve —
   each parameter falls back independently.
4d. **Given** an environment variable is set to an empty string, **When** the
   user runs a subcommand, **Then** the CLI treats it as unset and falls back
   to the config file.
5. **Given** the SDK returns an error, **When** the user runs a
   subcommand, **Then** the CLI outputs a human-readable error
   message to stderr and exits with a non-zero exit code.
6. **Given** invalid CLI filter or pagination input (for example,
    unknown enum value, malformed CSV IDs, or invalid `offset/limit`),
   **When** the user runs a subcommand, **Then** the CLI fails fast
   with a clear validation error and MUST NOT silently drop invalid values.
7. **Given** a command option mapped to an SDK enum (for example card
   `position`, `condition`, `textFormatTypeId`), **When** the user passes
   an unknown raw value, **Then** the CLI MUST fail with a validation
   error and MUST NOT coerce it to `nil`.
8. **Given** CLI help text lists allowed enum values, **When** a user
   passes any value shown in help, **Then** validation MUST accept it;
   help text and parser-accepted values MUST stay in sync.

---

### Edge Cases

- What if the CLI is run without a subcommand? The CLI MUST print
  help and exit with a non-zero code.
- What if the config file exists but contains invalid JSON? The CLI
  MUST output an error describing the configuration problem.
- What if the config file contains keys the CLI does not read? The CLI
  MUST ignore them. One such key is documented: `reference` — a path to a
  user-maintained file of Kaiten entity IDs, metadata, and working
  preferences, reserved for AI agent tooling. Agents locate the file
  only through this key; the conventional path is `reference.<ext>`
  next to the config file. The CLI never reads or validates the key or
  the file.
- What if the config file does not exist and no `--config` is passed?
  If the environment supplies the missing parameters, the CLI proceeds;
  otherwise it MUST output an error with instructions: set `KAITEN_URL` /
  `KAITEN_TOKEN`, pass `--config`, or create `~/.config/kaiten/config.json`.
- What if enum-like options are invalid (for example lane condition,
  column type, card state)? The CLI MUST fail with a validation error
  listing allowed values.
- What if comma-separated IDs/conditions contain invalid tokens?
  The CLI MUST fail and identify the invalid token; partial parsing
  is not allowed.
- What if pagination is invalid (`offset < 0`, `limit <= 0`,
  or above endpoint max)? The CLI MUST fail locally before calling SDK.
- What if a command exposes a parameter supported by the SDK (for example lane `rowCount`)?
  The CLI MUST forward the value to the SDK method and MUST NOT ignore it.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The CLI MUST be a thin wrapper over the SDK with no
  business logic of its own. The CLI parses the `--config` argument and the
  config file, assembles a unified Input, and passes it to the SDK.
- **FR-002**: The CLI MUST provide a subcommand for each SDK
  convenience method with corresponding arguments.
- **FR-002a**: The CLI MUST support a `--config` argument that points
  to the configuration file path. If omitted, CLI uses the default
  `~/.config/kaiten/config.json`.
- **FR-003**: The CLI MUST resolve each connection parameter independently in
   priority order: environment variable > selected config file. `KAITEN_URL`
   supplies the URL and `KAITEN_TOKEN` supplies the token; whichever is unset
   falls back to the selected config file (explicit `--config` path > default
   config path). An environment variable set to an empty string MUST be
   treated as unset — CI systems substitute an empty string for a missing
   secret, and an empty token must fail resolution rather than reach the API.
- **FR-004**: The CLI MUST output structured data to stdout and
  errors to stderr.
- **FR-005**: The CLI MUST exit with code 0 on success and
  non-zero on error.
- **FR-005a**: `create-document` and `update-document` MUST print the returned document, including its `uid`, and exit with code 0 when a successful response contains either a string or integer `schema_version` (SDK FR-030a).
- **FR-006**: Configuration is stored in two files in a shared
  directory `~/.config/kaiten/` (all platforms):
  - **`config.json`** — connection settings (url, token):
    ```json
    {
      "url": "https://company.kaiten.ru/api/latest",
      "token": "your-api-token"
    }
    ```
  - **`reference.<ext>`** — optional, user-maintained reference file of
    Kaiten entity IDs, metadata, and working preferences, in any format
    the user chooses (the extension is not fixed). Reserved for AI agent
    tooling; agents locate it only through the config's `reference` key,
    which may point anywhere — next to the config is the conventional
    place. The CLI does not read or write this file. Replaces the
    retired `preferences.json` that was managed by KaitenMCP.

  The CLI reads only `config.json`.
- **FR-007**: The CLI MUST use `swift-configuration`
  (`ConfigReader` + `FileProvider<JSONSnapshot>`) to read the
  config file. `swift-configuration` is a dependency of the CLI
  target only, not the SDK.
- **FR-008**: The CLI MUST NOT expose destructive delete commands for
  spaces, boards, or lanes.
- **FR-009**: The CLI MUST validate user-provided enum and list inputs
  before invoking SDK methods. Invalid enum values, malformed CSV tokens,
  or partially parseable lists MUST produce a validation error; silent
  dropping of invalid tokens is forbidden.
- **FR-010**: The CLI MUST validate pagination parameters before SDK
  invocation. Invalid values (`offset < 0`, `limit <= 0`, or values
  above endpoint/documented caps) MUST fail fast with a clear error.
- **FR-011**: If `config.json` exists but cannot be parsed or read,
  the CLI MUST return a configuration error. Configuration read errors
  MUST NOT be silently ignored.
- **FR-012**: CLI command arguments MUST stay behaviorally aligned with
  the mapped SDK method signature. If a CLI option is defined for a
  command (for example lane `rowCount` in update-lane), it MUST be
  forwarded to the SDK call.
- **FR-013**: CLI MUST keep help text and runtime validation aligned for enum-like options.
  Any value documented as allowed in help MUST be accepted by validation;
  stale/mismatched allowed-value lists are forbidden.
- **FR-014**: For options that map to SDK enums (for example card `position`,
  `condition`, `textFormatTypeId`), unknown values MUST produce validation errors.
  Silent dropping via optional coercion is forbidden.
- **FR-015**: CSV/list-style ID filters MUST use strict token parsing consistently
  across commands (including `list-users --ids`); malformed tokens MUST fail locally.
- **FR-016**: The only supported connection argument is `--config`. There are
  no `--url` or `--token` flags: a token in argv is visible to process lists
  and shell history. Connection input comes from the `KAITEN_URL` /
  `KAITEN_TOKEN` environment variables or the selected config file
  (`--config` path or default config path).
- **FR-017**: SDK inputs that are free-form JSON objects rather than scalars
  (card custom properties, batch-update `--attributes` and `--order-by`) MUST
  still be reachable from the CLI, as a single option carrying a JSON object
  string. The CLI MUST parse and validate that string locally before invoking
  the SDK method: input that is not a JSON object, or that does not decode
  into the mapped payload, MUST produce a validation error rather than being
  dropped or forwarded.

- **FR-018**: Command output MUST omit nested entities by default, keeping
  only scalar fields and `*_id` references. A `--expand` option MUST accept a
  comma-separated list of nested field names, or `all`, to include them.
  Expansion MUST stop after one level: an expanded value MUST itself be
  stripped of its own nested fields, so that response size follows the
  request rather than the shape of the entity graph. `Card.children` and
  `Card.parents` are arrays of cards, so unbounded expansion would not
  terminate on a cyclic graph.
- **FR-019**: The set of names `--expand` accepts MUST be derived from the
  response rather than from a per-command list, so it cannot drift out of
  sync with the API. An unknown name MUST produce a validation error listing
  the names the response does offer; silently ignoring it is forbidden.
  A response that contains entities but no nested fields MUST reject any
  `--expand` value.
- **FR-019a**: An empty result set MUST accept `--expand` rather than reject
  it. There is nothing to validate a name against, and failing here would
  make a filter that legitimately matched no rows return an error instead of
  an empty list.
- **FR-019b**: A field whose value is an empty collection MUST be treated as
  expandable even though it is kept by default. Judging expandability by the
  value's type alone would make the same `--expand` name succeed on one row
  and fail on the next depending on whether that row's collection happens to
  be populated. The cost is that a scalar ID array (`tag_ids` and the like)
  also appears expandable while empty, where expanding it is a no-op; a
  response cannot distinguish an empty list of IDs from an empty list of
  entities. Deriving the set from the OpenAPI schema at build time would
  remove that cost and is the intended long-term fix.
- **FR-020**: JSON output MUST be compact rather than pretty-printed, with
  keys sorted so that output is stable across runs.
- **FR-021**: Where a collection of entities is omitted, the CLI MUST replace
  it with an array of their ids **under the same key**, so the response still
  states that the relation exists. A single relation needs no such treatment —
  dropping `owner` leaves `owner_id` behind — but a collection had no
  fallback, and a card with members was indistinguishable from a card with
  none. Keeping the key means an empty collection and a populated one report
  the same field, which renaming to `member_ids` would not achieve.
  A consequence is that the element type depends on `--expand`: ids by
  default, entities when expanded. That is accepted; it is what `--expand`
  means, and it beats two field names for one relation.
  The CLI MUST NOT invent ids, and id arrays Kaiten sends itself (`tag_ids`,
  `parents_ids`) MUST be passed through untouched.
- **FR-021a**: Only entities may be trimmed, and an `id` is necessary to
  identify one, though for a single object not sufficient (FR-034). A
  nested value carrying no `id` is data rather than a
  reference — a card's `properties` holds custom field values shaped
  `{"id_714": [1088]}` — and MUST be passed through whole, whether it is an
  object or a collection. No `properties_id` exists to stand in for it, so
  dropping it would lose the values themselves rather than a reference to
  them, which is precisely the silent loss this trimming exists to prevent.
  Such fields MUST NOT be offered to `--expand`: never having been collapsed,
  there is nothing to restore.
- **FR-022**: Where the CLI knowingly passes through a field that
  misreports, the help of the affected subcommand MUST say so.
  `children_ids` and `children_count` undercount — both have been observed
  reporting eight children for a card that has eleven, and expanding
  `children` returns the same short list — so `get-card`, `list-cards`,
  `search-cards` and `list-card-children` each state it. The CLI MUST NOT issue extra requests
  to repair such a field: the cost is per row, and documenting the limit
  keeps one command one request.
- **FR-023**: A subcommand's help MUST describe the behaviour of its own
  endpoint and nothing else. It MUST NOT direct the reader to other
  subcommands: `kaiten --help` already lists them, cross-references are the
  first thing to rot, and a subcommand's help is not a guide to the CLI.
  Help MUST NOT explain the shell, `jq`, or how to consume the output, and
  MUST NOT carry worked examples or the evidence behind a stated limit —
  none of that is this CLI's behaviour to document. Properties shared by
  every response belong once in the root command's discussion.
- **FR-024**: Options carrying structured JSON (currently automation `--trigger`,
  `--conditions` and `--actions`) MUST be decoded and validated locally before the
  SDK call. Malformed JSON MUST produce a validation error naming the offending
  option; silently forwarding or dropping the value is forbidden.
- **FR-025**: `list-users` MUST expose every filter `listUsers` accepts:
  `--access-type-permissions`, `--exclude-members-by-entity-uid` and
  `--exclude-directly-added-members-by-entity-uid` alongside the existing
  `--type`, `--query`, `--ids`, `--limit`, `--offset` and
  `--include-inactive`.
- **FR-026**: Subcommands over list endpoints that the API pages (SDK
  FR-035) MUST expose the endpoint's pagination options — `--limit` and
  `--offset`, or `--limit` and `--last-user-id` for `list-space-users` — and
  their help MUST state the default page size, so a truncated result is
  never silent. They keep printing a plain array. `list-custom-properties
  --include-values true` MUST fail with a validation error instead of
  forwarding a value the API rejects.
- **FR-027**: `get-private-card-file`, `get-comment-file` and
  `get-custom-property-file` MUST print the full file metadata the API
  returns, not only the signed URL, and accept `--download`. The
  `--response-type` option of the card and custom property subcommands
  stays accepted for existing scripts; its help says the API ignores it. `update-private-card-file`,
  `update-comment-file` and `update-custom-property-file` expose the
  restricted access `PATCH` routes with `--name` and `--card-cover`. The
  help of the restricted GET subcommands states that the API answers 404
  for files uploaded without restricted access, and the help of
  `attach-card-file` states that Kaiten deprecated that upload (SDK
  FR-037).
- **FR-028**: Column, subcolumn and lane subcommands MUST expose the
  settings of SDK FR-038. `create-lane` and `update-lane` take
  `--last-moved-warning-after-days`, `--last-moved-warning-after-hours`
  and `--last-moved-warning-after-minutes`. `create-column`,
  `update-column`, `create-subcolumn` and `update-subcolumn` take those
  three plus `--archive-after-days`, `--card-hide-after-days`, `--rules`
  and `--external-id`; the subcolumn subcommands also take `--col-count`.
  The two update subcommands add `--prev-column-id`, `--next-column-id`
  and `--pause-sla`. On the updates, `--card-hide-after-days`,
  `--prev-column-id` and `--next-column-id` are string options: an empty
  string `""` sends JSON `null` (turning card hiding off, or moving the
  column to the beginning/end), a number sends that value, omitting the
  option leaves the field unchanged, and any other input MUST fail with
  a validation error before the request. On create,
  `--card-hide-after-days` is an integer option. `--wip-limit` keeps its
  integer form on create.
- **FR-029**: `list-cards` MUST expose every filter `listCards` accepts,
  including `--project-ids`, `--filter` (the base64-encoded condition tree,
  passed through unchanged) and `--broken-api`. A `search-cards` subcommand
  MUST wrap `searchCards` with the same filters plus `--start-position` and
  `--include-search-preview`; it prints the `result`/`position` object and
  takes no `--offset`, because Kaiten does not honour `offset` with
  `version=2`. Its help MUST state that consecutive pages overlap, so a
  card can appear on more than one page (per FR-022). Trimming (FR-021) MUST reach through the `result` array of a
  version=2 envelope as it does through a page's `items`; otherwise every
  row collapses to its id. `get-card` and `list-card-children` MUST expose
  `--broken-api`, `create-card` `--service-id`, and `update-card`
  `--ignore-planned-dates-recalculation`.
- **FR-030**: Space and board subcommands MUST expose every request
  attribute their SDK methods accept: `create-space --work-calendar-id`;
  `update-space --hidden-card-type-uids` (comma-separated) and `--settings`
  (JSON object); `create-board --top`, `--left`, `--columns` and `--lanes`
  (JSON arrays); `update-board --top`, `--left`, `--type`,
  `--cell-wip-limits` (any JSON value), `--move-parents-to-done`,
  `--hide-done-policies`, `--hide-done-policies-in-done-column`,
  `--move-from-space-id` and `--card-properties` (JSON array). JSON options
  follow FR-024. An empty `--columns` or `--lanes` array MUST fail locally
  with a validation error, because the API rejects it.
- **FR-031**: Subcommands over deprecated API surface MUST say so in their
  help (SDK FR-040). `get-board` and `get-space-board` state that the
  response's `cards` is capped at 100 since 2026-10-01 and no longer
  returned from 2026-11-01, and that the API pages a board's cards
  through `GET /cards` with `board_id`, `limit` and `offset`. `list-sprints` and `get-sprint-summary` stay
  available and state that the sprints API is deprecated: new sprints
  cannot be started since 2026-10-01, existing ones can still be read.
  `list-card-types` and `get-card-type` state that `properties` is
  deprecated in favour of `card_properties`.
  `list-custom-property-select-values` keeps `--v2-select-search` for
  existing scripts; its help says the parameter has no effect.
- **FR-035**: `update-column` and `update-lane` take `--wip-limit` as a
  string option following FR-028: an empty string `""` sends JSON `null`
  and removes the WIP limit (SDK FR-038), a number sets it, omitting the
  option leaves it unchanged, and any other input MUST fail with a
  validation error before the request.
- **FR-032**: `get-card-iterations-history` MUST accept `--with-details`.
  `create-checklist` MUST accept `--items-source-checklist-id`,
  `--exclude-item-ids` and `--source-share-id`; `create-custom-property`
  `--directory-id`, `--formula` and `--formula-source-card` (JSON, validated
  locally per FR-024); `update-custom-directory` `--expected-field-ids`;
  `update-card-blocker` `--due-date`, `--clear-due-date` (sends `null`,
  like `--clear-description` of `update-custom-directory`) and
  `--due-date-time-present` (SDK FR-042).
- **FR-034**: A single nested object MUST be omitted by default only when it
  carries an `id` and the same object also carries a reference to it,
  `<key>_id` or `<key>_uid` — `owner` beside `owner_id`. Otherwise it MUST
  be passed through whole: a user's `personal_settings` has an `id` but no
  `personal_settings_id`, so dropping it would lose the settings rather than
  a reference to them. `--expand` MUST still accept such an object's key as
  a no-op, so that naming it, which used to be the only way to get it back,
  does not start failing with an unknown-field error. An expanded
  value MUST be stripped by the same rule. Collections are unaffected and
  keep FR-021.
- **FR-037**: The root command MUST accept `-v` and `--version`, which print
  the CLI version to stdout and exit with status 0. The version MUST NOT be
  hardcoded in the Swift source: the source holds the fallback
  `development`, which every local or non-release build prints, and the
  release workflow replaces it with the release tag before building, so a
  binary built from the `2.3.0` tag prints `2.3.0`. The release workflow
  MUST fail if the built binary reports anything other than its tag.

### Non-Functional Requirements

- **NFR-001**: The CLI MUST compile and run on macOS (ARM) and
  Linux (x86-64 and ARM).
- **NFR-002**: CLI command source files MUST mirror the SDK/API domain
  grouping from Kaiten documentation (for example: cards, boards,
  spaces, users) while preserving existing command behavior.
- **NFR-003**: Security-sensitive inputs in CLI UX/documentation MUST follow
  least-exposure principles. Examples and docs MUST avoid recommending
  command-line token literals as the primary workflow.
- **NFR-004**: Linux release binaries MUST be statically linked, so they run
  regardless of the system's C library or its version. HTTPS still relies on
  the system's CA certificates.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: The CLI can be used in automation scripts — each
  subcommand accepts all input via environment variables or the selected
  config file and produces machine-readable output. A CI job can run the
  CLI with credentials passed entirely through the environment, writing
  no file to disk.
- **SC-002**: The CLI contains no duplication of SDK logic — each
  subcommand only calls the corresponding SDK method.
- **SC-003**: The CLI compiles and runs on macOS (ARM) and
  Linux (x86-64 and ARM).
