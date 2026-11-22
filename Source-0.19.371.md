# Development source 0.19.371

[Русский](https://github.com/MaikiOS/BuildWorks/wiki/Source-0.19.371-RU) · [Public alpha 0.19.330](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha)

This repository contains the development source snapshot for 0.19.371. The publicly downloadable package remains **0.19.330**: updating source does not publish a 0.19.371 binary. A 0.19.371 package was prepared privately for manual testing; it is not a public download.

## Changes since the public alpha

- **Precision placement:** F9 applies transforms to individual building pieces and supported functional objects. Admission checks actual permitted contact; furniture and similar objects can use wall or ceiling contact, while structural pieces retain native strength rules. The ordinary hammer does not inherit the F9 exceptions. Final native validation, resources, stations and permissions remain in force.
- **Blueprints and construction:** capture, edit and reuse individual parts, then run a paid construction queue. Selection accounts for support during intermediate construction. When stamina is insufficient, the queue waits for full recovery before retrying; an impossible cost remains blocked. Remaining parts and blockers are shown by the project workflow.
- **Editor:** selection and rendering work have been optimized, and the previous small part-count limit was removed. Capacity still depends on available resources and other limits; no unlimited size or performance is promised. Holding the configurable support key (default V) displays structural support coloring. A successful build or test does not establish large-blueprint frame rate or owner acceptance.
- **Hammer and grids:** boats/rafts retain native water placement. Optional additional points for the ordinary hammer are independent of F9. Ground and surface grid modes, display, snapping, step and the right-hand HUD share a coordinated workflow. Controls are configurable; consult the current HUD. Guide rail, line, curve and fill workflows use individual pieces and preserve native placement checks.
- **Curve and ground:** the .371 changes refine curve seams and evaluate terrain at the B end, reporting blocked or unattachable sections rather than silently accepting them. These paths have targeted stand evidence; their behaviour at a player's actual site still requires in-game verification.
- **Project board:** a loaded board can be targeted from up to 100 m only with the hammer and an unobstructed view, subject to the active local project context. Some actions, including cancellation, still require the player within 5 m. Range is measured from player to board; this is not a guarantee that distant objects are loaded or visible.

## Default controls

In the source defaults, F9 enters precision placement; Alt+BackQuote controls grid display and Shift+Q/E changes the step. Left Alt+E controls snapping when the active context permits it. J selects surface nodes or centers, K cycles the surface rotation step, H toggles face alignment, L controls the guide rail and P controls rug pass-through. BackQuote is the key beside 1 (Ё on a Russian keyboard). Bindings and availability are contextual; the in-game HUD and configuration show the effective controls. These defaults describe .371 source, not the public .330 ZIP.

Bare BackQuote toggles the ordinary hammer's additional points. The grid follows the surface under the aim automatically; the former Left Alt+Q surface switch was removed. With the hammer, L opens guide marking, Q/E select Line, Curve or Fill, and the left mouse button marks points. Enter advances the marking or previews the plan, then starts an eligible supported plan; Shift+Enter saves without starting. Backspace removes the last mark or returns a curve preview to editing. The actual HUD and final native validation govern each state.

## Dependencies and tested environment

[BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) provides the BepInEx 5 loader. YamlDotNet is included with the BuildWorks package. Original [OCDheim 0.3.4](https://thunderstore.io/c/valheim/p/javadevils/OCDheim/) is a separate compatible companion for its full terrain/tool feature set; its manifest requires [Jotunn 2.30.2](https://github.com/Valheim-Modding/Jotunn/releases/tag/v2.30.2). Do not install duplicate OCDheim copies. [PrecisionBuild](https://thunderstore.io/c/valheim/p/awuushy/PrecisionBuild/) is optional soft compatibility: some of its grid concepts are adapted into BuildWorks, its DLL is not included and is not required for curves.

One recorded test-profile log reports Valheim 1.0.21, BepInEx 5.4.23.6 (BepInExPack 5.4.2360), Jotunn 2.30.2 and OCDheim 0.3.4. This records one environment, not compatibility with every combination.

## Evidence and limits

The normal .371 build was installed in an isolated test profile and targeted stand checks passed. A manual .370 test reported curve-preview refusals; the .371 changes were checked on a stand, including model terrain and persistence in a test copy. Live gameplay at the affected .371 site, a second PC, multiplayer, full save/reload and HUD appearance are not established by that evidence. The public .330 release has its own documented evidence and limitations. Keep backups of profiles, projects, blueprints and configuration before changes.
