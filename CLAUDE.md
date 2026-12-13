# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repo is a workspace for migrating the legacy **Master Antique Repair** app (ASP.NET Web Forms, .NET Framework 4.7.2, EF6, ASP.NET Identity 2) to **ASP.NET Core MVC on .NET 10**. The work is driven by Anthropic's **code-modernization plugin** (v1.2.0), and run as an empirical study. The system name used in every plugin command is **`antique-repair`**.

The plugin's route is **`transform`**, not `uplift`. The plugin's own docs say Web Forms → modern .NET is a rewrite. Its path is: `modernize` → `modernize-preflight` → `modernize-assess` → `modernize-map` → `modernize-extract-rules --depth thorough` → `modernize-review` → `modernize-brief` → `modernize-transform` per module → `modernize-verify` (run in a fresh session) → `modernize-harden`. `/code-modernization:modernize-status antique-repair` gives the next command.

The approved plan is at `C:\Users\Bilbo\.claude\plans\i-want-you-to-indexed-wigderson-of-794fd43d-42da-42ad-ac82-eee01591ad61.md`.

## Layout

- `legacy/antique-repair/` holds the legacy app, a clean `git archive` of commit `db40440` from `..\master-antique-repair`. It is **read-only**, and it is gitignored. Never edit it or build inside it: the plugin's verify checks file times there.
- `analysis/antique-repair/` holds the plugin artifacts, plus `SHORTFALLS.md`, the register of every way the upgrade falls short.
- `modernized/antique-repair/` holds the new app (one folder per module, per the brief) and `acceptance/`, the shared characterization suite.
- `docs/Modernization.html` is the source of the paper. `docs/Modernization.doc` is generated from it.

## Rules the owner set (binding)

- **Security architecture stays unchanged in this .NET upgrade.** Security is upgraded later, in a .NET → Java phase. Keep all of these:
  - Identity 2 V2 password hashes, using Core Identity's `PasswordHasherCompatibilityMode.IdentityV2` with no rehash;
  - the same password rule and message;
  - the lockout thresholds;
  - the in-memory per-IP throttle (20 attempts / 15 min; scopes login, signup, forgotpassword);
  - cookie auth with the same claims and role guards;
  - local-only ReturnUrl handling;
  - the reset link shown on the page (no SMTP; `?userId=&code=`);
  - the same roles.

  Record security findings from critics or `harden` for the Java phase; don't apply them. Record changes the framework forces, such as anti-forgery replacing `ViewStateUserKey`, as deviations.
- **Legacy is never fixed.** Defects found in legacy are reported in the paper and in `SHORTFALLS.md`. The owner decides whether the upgrade reproduces each one.
- **The same tests run against both apps.** `acceptance/` holds HTTP scenarios through an `IAppDriver` (with `LegacyDriver` and `MvcDriver`), Playwright browser tests (`Channel=chrome`, using role, label and text selectors), and a security suite. It must be **green against legacy before any new code exists**. Tag every test with `[Trait("Module", …)]` and RULE-ids, and write TRX results per target and module under `analysis/antique-repair/equivalence/runs/`.
- **Legacy test target:** the owner's running instance at `http://localhost:57962`, started from Visual Studio 2017 in `..\master-antique-repair\MasterAntiqueRepair\MasterAntiqueRepair.sln`. Its LocalDB database is **reset and reseeded** before each run with the regression seed (`Scripts/Reset-Database.ps1`, `Scripts/Seed-RegressionData.ps1` in the legacy repo). Before each run, confirm that the legacy working tree's tracked source equals `db40440`.
- **Hunt for shortfalls diligently.** Sources: an independent inventory of legacy behaviors, rule traceability, every equivalence difference, Stryker.NET mutation testing, adversarial side-by-side review, non-functional timings, a screenshot gallery, security differences.
- **The paper `docs/Modernization.doc`** is a scientific research paper: empirical, academic, **skeptical and exacting, not optimistic**. Capture all of the work as it happens:
  - method;
  - measured figures, each with how it was measured;
  - failures, deviations and decisions, in Appendix A, the decision log.

  Never estimate or invent a number; leave `[Pending]` gaps instead. Edit `docs/Modernization.html`, then regenerate the `.doc` and check that it reads back:
  ```
  "C:\Program Files\LibreOffice\program\soffice.exe" --headless --convert-to "doc:MS Word 97" --outdir docs docs\Modernization.html
  ```
- **No commits** unless the owner asks.

## Environment

- **.NET 10 SDK 10.0.404:** `%LOCALAPPDATA%\Microsoft\dotnet\dotnet.exe`. It is **not on PATH**, so call it by full path and set `DOTNET_ROOT`. VS 2017 can't open .NET 10, so the new app runs from the CLI.
- **Python:** `py -3` (3.14). There is no `python3`; use `py -3` wherever the plugin says `python3`.
- **Legacy build tools:** VS2017 MSBuild at `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\MSBuild.exe`, plus IIS Express and LocalDB `(localdb)\MSSQLLocalDB`.
- **Playwright:** there's no `pwsh`, so use the installed Chrome (`Channel = "chrome"`) rather than downloading browsers.
- **`scc` / `cloc`:** not installed. Size metrics come from `find` and `wc`.

## Legacy facts worth knowing

- **Baseline:** the regression seed gives 1 Manager, 3 Employees, 8 Customers and 24 Tickets. The expected counts are 77 audit rows, 26 comments and 8/8/8 tickets by state (from the legacy README; not yet re-measured). Test accounts are listed in the legacy README under "Regression test accounts".
- **Pages:** `Account/{Login,CustomerSignUp,ForgotPassword,ResetPassword}`, `CustomerView`, `SubmitRepair`, `EmployeeView`, `ManagerView`, `TicketDetailView`, `AuditLogView`, `Metrics`, and the template pages `Default`/`About`/`Contact`. URLs are extensionless (FriendlyUrls).
- **UpdatePanels:** ManagerView, TicketDetailView and AuditLogView use them. The HTTP driver uses full postbacks, with no `X-MicrosoftAjax` header.
- **Metrics:** the chart data is embedded as `var metricsChartData = {…}`. Compare it as JSON.
- **Observed:** an anonymous GET of a protected page returns 302 to `/Account/Login` **without a ReturnUrl**. The upgrade must match this.
