<div align="center">

# Kayn Shipwright

**Build the layout. Keep your place. Review the export.**

Offline Starsector hull-layout editor · Windows x64 · **2.0.1**

[Quick start](#start-building) · [Code map](docs/code-map.md) · [Release history](docs/releases.md)

</div>

![Verdant in Shipwright. A weapon mount turns and its firing arc narrows, a collision vertex moves, the shield radius changes, and the design package opens for export review.](docs/images/shipwright-showcase.gif)

| Missing-installation guide | Farewell close dialog |
| --- | --- |
| ![2.0.1 Oops guide with fixed v11 Wink](docs/images/shipwright-2.0.1-oops.png) | ![2.0.1 close dialog with v4 farewell salute](docs/images/shipwright-2.0.1-close.png) |

Actual 2.0.1 packaged application captures; legacy appearance preferences do not change these state-specific illustrations.

## Start building

1. Follow the [build instructions](#tested-source) to launch the editor from source. To create a portable Windows folder, run `npm run package`, then open **Kayn Shipwright.exe** inside it.
2. Use **Open / import** to open a project, import a PNG, browse Starsector ships, or load the example. PNG batches can be dropped anywhere in the window.
3. Select a mount or choose **Weapons**, **Engines**, **Shield**, or **Collision bounds**. Edit with handles or exact fields. Undo and Redo track completed edits.
4. **Save project** keeps an editable `.shipwright.json` with its embedded sprite. **Review export** checks the chosen scope and format before the destination step.

Game files are read-only import sources. New copies keep their own IDs. A design package still needs gameplay stats, variants, mod metadata and game testing before release as a mod.

## A workspace with room to think

| Studio, the default | Canvas focus, your choice |
| --- | --- |
| Tools and searchable mounts on the left, canvas in the middle, selected properties on the right. | Wider canvas with compact tool and mount pickers; the inspector remains available. |
| Less-used ship, placement and layer settings open when needed. | Keeps the same design, edits, history and zoom. The layout choice is remembered. |

<details>
<summary>See the two layouts</summary>

![Studio workspace](docs/images/studio.png)

![Canvas focus workspace](docs/images/canvas-focus.png)

</details>

## What you can edit

| Area | Controls and behavior |
| --- | --- |
| Weapons | Position, grouped positions, category, size, mount type, direction, firing arc and mirror copy. Selected mounts keep their label visible. |
| Engines | Add, copy, mirror and delete; position, width, exhaust direction/length, contrail and style. |
| Shield | Center and radius. Radius zero hides the editor circle; gameplay shield type remains a ship stat. |
| Collision | Validated closed outline, nearest-edge insertion, vertex movement/deletion, rectangle/clear actions and collision radius. PNG drafts can receive an automatic outline. |
| Scale | Resize hull and geometry together; compare with class references at a common scale. |
| Workspace | Up to 16 designs, independent history/view state, recovery of unsaved drafts, Save All and batch layout export. |
| Library | Search game/mod sources, preview sprites and open independent copies from a persistent import library. |

Right-click the canvas for the tool menu. Escape cancels an active gesture. Save and export finish an active gesture before taking their snapshot.

## Know what is kept

**Save** writes an editable project. **Export** writes a layout or design package and does not mark unsaved work as saved. **Recovery** restores open designs after restart; undo history starts fresh.

The close screen offers **Keep editing**, **Close with recovery**, and **Close all**. Keep editing has initial focus; Escape returns to the workspace. Close with recovery waits for the write. Close all explicitly clears the two workspace recovery copies; saved project files stay on disk.

![Current farewell assistant and explicit close choices](docs/images/shipwright-2.0.1-close.png)

Design packages contain editable projects, `.ship` layouts, sprites, labeled previews and one SHA-256 manifest. Combined export creates one pack for all selected designs. Package name/version are export metadata. Recognized packages update through staged publication; unrecognized folders and conflicting paths block replacement.

## Why I changed it

I found that many visible controls competed with the selected ship. I wanted a clear path from choosing a tool to editing its properties, so Studio keeps those areas in a stable order and moves occasional settings into expandable sections.

I thought a larger canvas should remain an easy choice, so Canvas focus reuses the same editor state. I wanted export scope and recovery consequences to be visible before a decision, so I added export review and explicit file-state wording. The saluting assistant follows the visual style of the folder-location guide without changing any close action.

## Develop and verify

### Tested source

The tested source revision is `b1f0cab7b256f117a2506571bd8538b8d55ea110`. To reproduce it from a clone, use `git switch --detach b1f0cab7b256f117a2506571bd8538b8d55ea110` and run the commands below from the repository root. The Shipwright project maintainer owns the verification record.

On Windows x64, a fresh locked restore and build passed all 74 unit tests. The portable application opened the original 23-mount Verdant demo and passed the unsaved-close check. All five class comparisons passed on a profile without a game installation and on a separate profile with the five locally installed sprites. The application archive contained 31 files, including Verdant and four UI PNGs. It contained no stock game sprites, editable masters or historical screenshots. Packaging a renamed stock Talon in place of Verdant failed. These checks cover the editor and its portable build; game playtesting was outside this verification.

Use a Node runtime that supports direct TypeScript execution. The source revision above was tested on Windows x64 with Node 26.13.1 and npm 12.2.3. Dependencies are pinned in `package-lock.json`.

Follow the [working standards](docs/working-standards.md) for ownership, file preservation,
failure/recovery checks and evidence. `npm run test:persistence` runs the focused file
and recovery regressions; the full `npm test` command includes them too.

```sh
npm ci
npm run build
npm test
npm start
```

Verdant and the project’s UI artwork are included. The five Starsector class-reference PNGs stay in the user’s game installation. Opening the comparison reads available sprites locally. Without a game installation, the comparison draws labeled outlines at the original reference dimensions. Both modes use the same scale.

```sh
npm run package
```

For an isolated verification of the portable build, run these commands from the checkout root. An empty installation list exercises the dimensions-only comparison. To also check locally installed reference sprites, use a fresh profile and set `SHIPWRIGHT_LOCATION_CANDIDATES` to a JSON array containing the game installation folder.

```powershell
$env:SHIPWRIGHT_EXECUTABLE = (Resolve-Path 'release-v2.0.1/portable/Kayn Shipwright-win32-x64/Kayn Shipwright.exe').Path
$env:SHIPWRIGHT_USER_DATA = Join-Path ([IO.Path]::GetTempPath()) ('shipwright-check-' + [guid]::NewGuid())
$env:SHIPWRIGHT_TEST_HIDDEN = '1'
$env:SHIPWRIGHT_LOCATION_CANDIDATES = '[]'
npm run test:packaged
npm run test:classes
```

For the other UI suites, use an ordinary test window with a disposable profile:

```powershell
$env:SHIPWRIGHT_EXECUTABLE = (Resolve-Path 'release-v2.0.1/portable/Kayn Shipwright-win32-x64/Kayn Shipwright.exe').Path
Remove-Item Env:SHIPWRIGHT_TEST_HIDDEN -ErrorAction SilentlyContinue
$env:SHIPWRIGHT_USER_DATA = Join-Path $PWD 'test-results/disposable-profile'
node tests/studio-ui.cjs
node tests/geometry-ui.cjs
node tests/workspace-ui.cjs
node tests/close-ui.cjs
node tests/release-soak.cjs
```

See [verification](docs/verification.md), [functions, triggers and ownership](docs/code-map.md), [import behavior](docs/import-from-starsector.md), and [debugging](docs/debugging.md).

The historical 2.0.0 release passed 63 unit tests and 13 packaged application suites. For current 2.0.1 verification (73 unit tests and scoped actual packaged/installed checks), see [2.0.1 release notes](docs/release-2.0.1.md). A separate bounded probe exercised 700 edits, 70 layout switches and 70 export-review cycles; a blocked-write heap probe checked recovery retention. These checks do not establish universal compatibility, long-session leak freedom, full accessibility, power-loss durability, or game verification. A historical intermittent cold aim-drag symptom remains without a confirmed cause; current aim contracts pass. Unsupported source geometry and duplicate IDs are reported rather than silently rewritten.

The original editor code in this checkout is available under the Apache License, Version 2.0 with the Commons Clause License Condition v1.0. You may use, modify and share it under the [combined terms](LICENSE). The condition restricts selling products or services whose value comes entirely or substantially from the editor. It does not grant rights to supplied ships or sprites, other artwork, screenshots, or third-party software. Portable builds made from this checkout include the terms in `LICENSE-Shipwright.txt` beside the executable, alongside the Electron and Chromium notices.

The source checkout uses fixed state artwork: v11 Wink for the missing-location
Oops guide and a separate farewell salute for closing. See
[dialog artwork](docs/dialog-artwork.md) for provenance and both source and packaged checks.
Version 2.0.1 keeps the same application identity and workspace format. See [2.0.1 release notes](docs/release-2.0.1.md) for its own verification scope.
