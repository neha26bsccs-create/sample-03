# Implementation Plan — RainWater Calculator

> **Documentation Location:** Repository root (`IMPLEMENTATION_PLAN.md`, per `PROMPT.md` Step 2)  
> **App Name:** RainWater Calculator (`rainwater_calculator`)  
> **Working Folder:** `Source-Code/`  
> **Platform:** Android & Web (Flutter, Material 3, Offline-First)  
> **Commit Workflow:** Two-commit progression via `commit-progression-changelog-builder` (primary commit + separate `docs(changelog): record progression for <hash>` commit, then push to `origin`)

---

## 1. Goal & Outcome

- **Statement:** RainWater Calculator is an offline-first Flutter mobile app that helps homeowners, students, and facility planners estimate rooftop rainwater harvesting potential, recommended storage size, and water-saving impact.
- **Outcome:** Opening the app provides a polished Material 3 dashboard, a validated rainwater harvesting calculator with instant results, persistent local calculation history (`shared_preferences`), and an actionable offline harvesting guide—verified by `flutter analyze`, `flutter test`, development screenshots, release APK/AAB builds, and a complete `CHANGELOG.md` progression.

---

## 2. Current Baseline Snapshot

| Area | Current State |
|---|---|
| Git History | `15fc44f Initial commit` (1 commit on current branch) |
| App Shell | `Source-Code/lib/app.dart` renders 4-tab `NavigationBar` with `IndexedStack` |
| Screens | `dashboard_screen.dart` has hero card; `calculator_screen.dart`, `history_screen.dart`, `guide_screen.dart` are placeholders |
| Theme | `Source-Code/lib/theme/app_theme.dart` exists (light & dark Material 3 themes) |
| Dependencies | `material_ui: ^1.14.0`, `shared_preferences: ^2.5.3`, `flutter_lints: ^6.0.0`, `flutter_launcher_icons: ^0.14.3` |
| Existing Screenshot | `assets/screenshots/01-app-shell.png` |
| Existing Tests | `Source-Code/test/widget_test.dart` (1 smoke test verifying navigation shell) |
| Agent Wiring | `.agents/skills/commit-progression-changelog-builder/SKILL.md` active; `setup/keylogger/Windows/logs/` contains untracked session log |
| Known Issue | Unresolved Git merge conflict markers (`<<<<<<< HEAD`) exist in `setup/README.md`, `setup/AGENTS.md`, and `setup/COMMIT_COMMAND.md` |

---

## 3. Architecture Overview

### Screens & Bottom Navigation

| Tab Index | Nav Label | Screen | Responsibility |
|---|---|---|---|
| 0 | `Home` | `DashboardScreen` | Summary metrics from saved estimates, hero CTA, quick access to calculator & guide |
| 1 | `Calculate` | `CalculatorScreen` | Rooftop area, rainfall, roof material runoff factor, household usage inputs, validation, computed output & save action |
| 2 | `History` | `HistoryScreen` | Saved calculations list persisted locally, detail view, delete/clear actions, empty state |
| 3 | `Guide` | `GuideScreen` | Offline rainwater harvesting best practices, filtration/maintenance tips, category browsing |

### Data Model & Local Persistence (Offline-First)

- **`HarvestCalculation` model** (`lib/models/harvest_calculation.dart`):
  - `id`, `title`/`label`, `roofAreaSqm`, `annualRainfallMm`, `roofMaterial` (with runoff coefficient), `efficiencyFactor`, `householdMembers`, `estimatedAnnualLiters`, `recommendedTankLiters`, `estimatedMonthlyLiters`, `createdAt`.
  - `toJson()` / `fromJson()` for deterministic serialization.
- **`CalculationStorageService`** (`lib/services/calculation_storage_service.dart`):
  - Backed by `shared_preferences` (already installed in `Source-Code/pubspec.yaml`).
  - Stores a JSON-encoded list of calculations locally; supports `loadAll()`, `save()`, `deleteById()`, and `clearAll()`.
- **No login / no backend required:** All data remains on-device and works completely offline.

### Theme & Folder Structure (`Source-Code/lib/`)

```text
Source-Code/lib/
├── main.dart                                  # App entry point
├── app.dart                                   # MaterialApp, NavigationBar, theme mode state
├── core/
│   └── constants.dart                         # Runoff coefficients, unit constants, storage keys
├── models/
│   └── harvest_calculation.dart               # Calculation record model + JSON serialization
├── services/
│   ├── rainwater_calculator_service.dart      # Pure calculation logic & tank sizing formulas
│   └── calculation_storage_service.dart       # Local persistence via shared_preferences
├── providers/
│   └── calculation_controller.dart            # ChangeNotifier state for history & dashboard sync
├── routes/                                    # Reserved for detail/modal navigation helpers if needed
├── screens/
│   ├── dashboard_screen.dart                  # Home dashboard with live summary stats
│   ├── calculator_screen.dart                 # Interactive calculator form & result card
│   ├── history_screen.dart                    # Persisted calculation history list & actions
│   └── guide_screen.dart                      # Offline harvesting & maintenance guide
├── theme/
│   └── app_theme.dart                         # Material 3 light & dark ThemeData
├── utils/
│   └── formatters.dart                        # Number, volume (L/kL), and date formatting helpers
└── widgets/
    ├── metric_card.dart                       # Reusable dashboard/result metric card
    └── calculation_list_tile.dart             # Reusable history list item
```

---

## 4. Milestone Plan (Setup to Submission)

Each milestone is a single, working, commit-ready increment verified before moving forward.

### M0 — Setup, Environment Audit & Baseline Cleanup
**Scope:** Verify tools (`flutter`, `git`, `python`, `adb`), inspect repo layout, verify agent wiring (`commit-progression-changelog-builder`), resolve merge conflict markers in `setup/README.md`, `setup/AGENTS.md`, and `setup/COMMIT_COMMAND.md` (with user approval), check `origin` remote and Windows keylogger status.

- **Deliverables:** Tooling audit table, clean `setup/` docs without conflict markers, confirmed Git branch/remote.
- **Screenshot:** None (audit/setup phase).
- **Acceptance Criteria:**
  - [ ] `flutter --version`, `git --version`, `python --version`, and `adb devices` outputs recorded in a PASS / MISSING table.
  - [ ] No secrets or `android/local.properties` are tracked by Git.
  - [ ] `.agents/skills/commit-progression-changelog-builder/SKILL.md` is confirmed active.
  - [ ] Merge conflict markers in `setup/README.md`, `setup/AGENTS.md`, and `setup/COMMIT_COMMAND.md` are resolved (or explicitly deferred with user confirmation).
  - [ ] Windows keylogger status is checked and reported accurately without fabricating logs.
  - [ ] Checkpoint committed via the two-commit changelog workflow after user confirmation.

---

### M1 — Plan Approval & Architecture Scaffold
**Scope:** Approve `IMPLEMENTATION_PLAN.md`, finalize the `Source-Code/lib/` folder/file skeleton with compiling stubs matching Section 3, confirm baseline app shell renders cleanly on web/Android.

- **Deliverables:** Approved `IMPLEMENTATION_PLAN.md`, compiling `lib/` directory structure matching the plan, verified baseline `origin` push.
- **Screenshot:** `assets/screenshots/01-app-shell.png` (already captured; refresh only if shell UI changes).
- **Acceptance Criteria:**
  - [ ] `IMPLEMENTATION_PLAN.md` exists at repo root and is approved by the user.
  - [ ] `Source-Code/lib/` matches the planned folder/file structure with no unused or broken imports.
  - [ ] `flutter analyze` passes with **0 errors**.
  - [ ] `flutter test` passes all existing tests.
  - [ ] Checkpoint committed (primary + `docs(changelog)`) and pushed to `origin`.

---

### M2 — Domain Models, Calculation Engine & Theme Polish
**Scope:** Implement `constants.dart`, `harvest_calculation.dart`, `rainwater_calculator_service.dart`, `formatters.dart`, and polish `app_theme.dart` with consistent Material 3 light/dark tokens and an optional theme mode toggle in the app bar/dashboard.

- **Deliverables:** Pure, testable calculation engine covering roof area, rainfall, runoff coefficient, system efficiency, annual/monthly yield, and recommended tank capacity; refined light/dark theming.
- **Screenshot:** `assets/screenshots/02-theme-and-shell.png` (light/dark verified shell).
- **Acceptance Criteria:**
  - [ ] Runoff formula is documented and deterministic: `annualLiters = areaSqm * rainfallMm * runoffCoefficient * efficiencyFactor`.
  - [ ] Roof material presets (e.g., Metal, Concrete/RCC, Tile, Asphalt) have clearly defined coefficients.
  - [ ] Unit tests cover standard calculations, edge values (0, decimals, large roofs), and `toJson()` / `fromJson()` round-trips.
  - [ ] Light and dark themes both render cleanly with readable contrast.
  - [ ] `flutter analyze` reports **0 errors** and `flutter test` passes.
  - [ ] Screenshot captured (or marked `"screenshot not captured"` if unavailable) and referenced in `CHANGELOG.md`.

---

### M3 — Interactive Rainwater Calculator Screen
**Scope:** Build `CalculatorScreen` with form inputs (label/location, roof area, annual rainfall, roof material selector, optional unit toggle `m²`/`ft²` and efficiency slider), inline validation, computed results breakdown card, and **Save to History** action.

- **Deliverables:** Complete calculator workflow with live/on-submit feedback, clear validation errors, and reusable `metric_card.dart`.
- **Screenshot:** `assets/screenshots/03-calculator.png`
- **Acceptance Criteria:**
  - [ ] Rejects empty, non-numeric, zero, or negative roof area/rainfall inputs with clear inline error messages.
  - [ ] Selecting different roof materials updates the runoff coefficient and computed estimate accurately.
  - [ ] Displays annual yield (L), monthly average (L), and recommended storage tank size (L) clearly.
  - [ ] Pressing **Save** stores the estimate in state and shows confirmation feedback (e.g., `SnackBar`).
  - [ ] Widget tests verify form validation and successful calculation output.
  - [ ] `flutter analyze` reports **0 errors** and `flutter test` passes.
  - [ ] Screenshot captured and committed via the two-commit workflow.

---

### M4 — Local Persistence & History Screen
**Scope:** Implement `CalculationStorageService` (`shared_preferences`), `CalculationController` (`ChangeNotifier`), `calculation_list_tile.dart`, and full `HistoryScreen` with saved records list, empty state, detail sheet/dialog, single-item delete, and clear-all confirmation.

- **Deliverables:** Fully offline persistent history synced between Calculator, History, and Dashboard.
- **Screenshot:** `assets/screenshots/04-history.png`
- **Acceptance Criteria:**
  - [ ] Saved calculations persist across full app restarts using `shared_preferences`.
  - [ ] Empty state is shown gracefully when no calculations exist.
  - [ ] Tapping a saved item opens a clear breakdown of its inputs and results.
  - [ ] Deleting an individual item or clearing all updates both UI and local storage (with confirmation for clear-all).
  - [ ] Unit/widget tests cover persistence save/load/delete using mocked `shared_preferences`.
  - [ ] `flutter analyze` reports **0 errors** and `flutter test` passes.
  - [ ] Screenshot captured and committed via the two-commit workflow.

---

### M5 — Dashboard Live Summary & Harvesting Guide
**Scope:** Connect `DashboardScreen` to `CalculationController` to display real latest/aggregate stats (saved count, total estimated annual harvest, latest tank recommendation) plus quick navigation CTAs. Build `GuideScreen` with structured offline harvesting topics (components, filtration, maintenance, safety, seasonal tips) and simple category filtering/search.

- **Deliverables:** Data-driven Home dashboard and complete offline Guide screen.
- **Screenshot:** `assets/screenshots/05-dashboard-and-guide.png`
- **Acceptance Criteria:**
  - [ ] Dashboard reflects live saved history data (shows helpful starter state when history is empty, updates immediately after saving/deleting).
  - [ ] Quick-action CTA navigates directly to the Calculate/Guide tab.
  - [ ] Guide covers at least 4 practical sections with clean Material 3 cards/expansion tiles and readable typography.
  - [ ] Category filter or search works offline with zero crashes and handles empty filter results.
  - [ ] Widget tests verify dashboard state updates and guide content rendering.
  - [ ] `flutter analyze` reports **0 errors** and `flutter test` passes.
  - [ ] Screenshot captured and committed via the two-commit workflow.

---

### M6 — Quality Hardening, Release Builds & Final Submission
**Scope:** Run final verification suite, build release Android artifacts, update `README.md` (replacing all `<...>` placeholders with real project info, screenshots, and test results), optional custom app icon if `assets/icon.png` is provided, verify Windows keylogger status, commit final state via two-commit workflow, and present the final submission report.

- **Deliverables:**
  - `apk/rainwater_calculator-1.0.0.apk` (built locally, **not committed** unless explicitly requested)
  - `apk/rainwater_calculator-1.0.0.aab` (built locally, **not committed** unless explicitly requested)
  - Updated `README.md` with description, outcome, features, screenshots, tech table, and test results
  - Complete `CHANGELOG.md` history
  - Final submission report
- **Screenshot:** `assets/screenshots/06-final-submission.png` (final polished app view)
- **Acceptance Criteria:**
  - [ ] Final `flutter analyze` completes with **0 errors**.
  - [ ] Final `flutter test` passes with **all tests green** (real command output recorded).
  - [ ] `flutter build apk --release` succeeds and output is copied to `apk/rainwater_calculator-1.0.0.apk` with file size reported.
  - [ ] `flutter build appbundle --release` succeeds and output is copied to `apk/rainwater_calculator-1.0.0.aab` with file size reported.
  - [ ] Large `.apk`/`.aab` binaries are **not** committed to Git (only `apk/README.md` stays tracked).
  - [ ] `README.md` has no remaining `<...>` template placeholders and links valid screenshot files in `assets/screenshots/`.
  - [ ] Keylogger check run (on Windows) and status accurately reported.
  - [ ] Final two-commit checkpoint pushed to `origin` with no force-push.

---

## 5. Checkpoint & Screenshot Matrix

Each checkpoint produces **2 commits** (primary commit + `docs(changelog): record progression for <hash>`). No empty/padding commits.

| Checkpoint | Milestone | Target Screenshot | Commits Added | Cumulative (incl. `15fc44f`) |
|---|---|---|---|---|
| C1 | M0 — Setup & audit cleanup | — | 2 | 3 |
| C2 | M1 — `IMPLEMENTATION_PLAN.md` | `01-app-shell.png` (existing) | 2 | 5 |
| C3 | M1 — `lib/` skeleton & config | — | 2 | 7 |
| C4 | M2 — Models, formulas & theme | `02-theme-and-shell.png` | 2 | 9 |
| C5 | M3 — Calculator screen | `03-calculator.png` | 2 | 11 |
| C6 | M4 — Storage & History screen | `04-history.png` | 2 | 13 |
| C7 | M5 — Dashboard & Guide | `05-dashboard-and-guide.png` | 2 | 15 |
| C8 | M6 — Polish, tests & README | `06-final-submission.png` | 2 | 17 |
| C9 | M6 — Final submission state | — | 2 | 19 |

> *Note:* If a milestone naturally splits into two working increments (e.g., History storage + History UI, or Dashboard + Guide), that adds 2 clean commits (bringing the total to 21+, meeting the `PROMPT.md` 20-commit target organically with zero filler).

---

## 6. Verification Gates

| Gate | Command (from `Source-Code/` unless noted) | Pass Condition |
|---|---|---|
| Static Analysis | `flutter analyze` | 0 errors |
| Unit & Widget Tests | `flutter test` | All tests pass |
| Android APK Build | `flutter build apk --release` | Succeeds; copied to `apk/rainwater_calculator-1.0.0.apk` |
| Android AAB Build | `flutter build appbundle --release` | Succeeds; copied to `apk/rainwater_calculator-1.0.0.aab` |
| Keylogger Check (Windows) | `setup\keylogger\Windows\check.ps1` (from repo root) | Real status reported (`BUILT` / `RUNNING` / `LOGGING` or unavailable) |
| Changelog Integrity | Inspect `CHANGELOG.md` top entry | Matches latest commit hash with Summary & Keylogger Report |

---

## 7. Final Submission Checklist

- [ ] App name & package ID documented (`RainWater Calculator` / `com.example.rainwater_calculator`).
- [ ] All planned milestones M0–M6 completed and verified.
- [ ] Total commit count and hashes listed.
- [ ] 5–6 real screenshots saved in `assets/screenshots/` and referenced in `README.md` / `CHANGELOG.md`.
- [ ] Real `flutter analyze` and `flutter test` outputs recorded.
- [ ] APK and AAB paths and file sizes reported (binaries untracked unless requested).
- [ ] Keylogger status accurately reported.
- [ ] All commits pushed to `origin` cleanly.

---

## 8. Risks & Open Questions

1. **Unresolved merge conflicts in `setup/`:** `setup/README.md`, `setup/AGENTS.md`, and `setup/COMMIT_COMMAND.md` currently contain `<<<<<<< HEAD` markers. Decide whether to keep the `HEAD` (`.agents/skills/commit-progression-changelog-builder`) version or the `.github/skills/commit` version before M0 closes.
2. **Release signing:** Release builds use Flutter's debug signing config by default (`apk/README.md`). A production keystore is required if publishing to Google Play.
3. **Commit message & checkpoint gate:** Every checkpoint requires explicit user confirmation and uses the two-commit progression skill before pushing to `origin`.
4. **`README.md` placeholders:** Root `README.md` still has template placeholders (`<App Name>`, `<Chest Number>`, `<Line 1...>`, etc.) that must be filled in before M6 submission.
5. **Keylogger logs:** Confirm whether the untracked log `setup/keylogger/Windows/logs/2026-12-31__13-22-21.log` is the active session log for the Keylogger Report (remember `*.log` is normally gitignored).
