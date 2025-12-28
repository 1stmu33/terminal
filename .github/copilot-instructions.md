## Copilot / Agent Instructions

These notes are for AI coding agents to be immediately productive in this repository.

- **Big Picture:** This is a C++ monorepo containing the Windows Terminal app, the classic Console Host (`conhost`/OpenConsole), and shared components. Major source roots: [src/terminal](src/terminal), [src/renderer](src/renderer), [src/host](src/host), [src/interactivity](src/interactivity), and [src/cascadia](src/cascadia).

- **Why things are split:** Shared low-level components (text buffer, VT parser, renderer) are implemented to be reused by both Terminal and Console. Changes must respect those boundaries: UI/packaging lives in `cascadia` and `packages`, platform/renderer code lives under `renderer` and `host`.

- **Build & developer workflow (examples):** Preferred on Windows using PowerShell. Typical build commands (from the repository `README.md`):

```powershell
Import-Module .\tools\OpenConsole.psm1
Set-MsBuildDevEnvironment
Invoke-OpenConsoleBuild
```

- **Visual Studio / Debugging:** In VS, set the startup/deploy project to `CascadiaPackage` and enable native-only debugging for the package (see `README.md` "Running & Debugging"). When building tests, use the solution and the `Invoke-OpenConsoleBuild` helper.

- **Tests & runsettings:** Unit tests use the runsettings files in the repo root (e.g., `unit.tests.x64.runsettings`). Look for test targets under `src/*/test*` and `testlist/`.

- **Repository conventions & patterns:**
  - C++ style: modern C++ + STL + WIL — prefer existing helper utilities. Search for `WIL` usages to follow RAII patterns.
  - Text handling: code frequently works with UTF-16/UTF-8 buffers and the shared text buffer types — refer to `src/buffer` for canonical patterns.
  - Rendering: the `renderer/atlas` and `renderer/*` modules encapsulate drawing; changes that cross renderer/host must preserve public interfaces.

- **Key files to reference when making changes:**
  - Repository README: [README.md](README.md)
  - Contributor guide: [CONTRIBUTING.md](CONTRIBUTING.md)
  - Coding style/architecture notes: [doc/STYLE.md](doc/STYLE.md)

- **Packaging & runs used by maintainers:** There are tasks in the workspace and PowerShell helpers under `tools/` (see `tools\OpenConsole.psm1`). Packaging for the app is orchestrated around `CascadiaPackage`.

- **When proposing changes:**
  - If the change touches shared components (buffer, VT parser, renderer), include a short rationale explaining impact on Console vs Terminal.
  - Prefer small, well-scoped PRs that update tests or add regression tests where behavior changes.

- **Files/directories worth scanning for examples:**
  - [src/terminal](src/terminal) — Terminal-specific glue and features
  - [src/host](src/host) — Console host implementation
  - [src/renderer](src/renderer) — rendering subsystems
  - [tools](tools) — build and developer helper scripts (PowerShell helpers)

- **Avoid assumptions:** Don't change packaging/installer flows without testing in the `CascadiaPackage` project. If you need environment-specific steps, reference `README.md` and `tools\OpenConsole.psm1` for canonical commands.

If anything here is unclear or you want this expanded (examples for tests, a mapping of major classes, or common refactor patterns), say which section to expand.
