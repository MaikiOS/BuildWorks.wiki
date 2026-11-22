# BuildWorks Wiki

**Development source .371:** [current controls, building, blueprints, dependencies, roadmap and evidence](https://github.com/MaikiOS/BuildWorks/wiki/Source-0.19.371). Public installable release: [alpha .330](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha). Older content below describes earlier versions unless noted.

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Home-RU)

**Installable alpha: 0.19.330.** [Download and release notes](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha).

**Alpha 0.19.330 — 7 November 2026.** Accepted development source: `9e289a2f31dd26aa50708a973db11a0067745425`. This alpha adds the accepted F9 transformation work, functional-object contact-support code and world-grid implementation. The automated evidence covers 187 F9 route checks, 105 support checks in six groups, targeted world-grid mathematics, normal/QA builds with 0 errors and 0 warnings, host-API checks and 1,311 localization keys. These checks substitute parts of the game host and do not establish complete gameplay.

**Bounded game observations:** isolated QA testing used Valheim 1.0.21 and BepInEx 5.4.23.6. Actual F9 input G → X → 1 moved the preview by 1 m and Esc restored it. Two stools and an empty chest resting on them were placed through the normal final placement/payment path, consuming 8 FineWood and 10 Wood in total. Actual S input set the chest preview to 0.75; R/Y and G/Y input adjusted its rotation and height. After a complete process restart, all three positions and recorded rotations matched and the empty chest opened. Opening used the native interaction through the QA bridge; a physical E keypress was not proved. These are narrow QA-build observations, not acceptance of every furniture object or every mod stack.

**Important limits:** chest scale persistence after reload is NOT confirmed. The pre-reload native scale cache was 0.75 and the post-reload cache was 1; actual Transform.localScale was not read after reload, so neither a retained reduced size nor an actual root scale of 1 is established. ZDO IDs changed; persistent identity is not accepted. Neither stool was removed: alternative support, loss of the last support and drops remain untested. World-grid visuals/snapping, selected-pivot behaviour and the full editor are not accepted in game. Multiplayer and an overall FPS improvement remain unverified. The complete roadmap remains required; this is not beta.

**Archive scope update:** the ZIP's QA_SCOPE_EN/RU.txt describes an earlier test stage and says that paid construction/reload were unconfirmed. The later observations and limits above update that record; the ZIP itself has not been repacked. Read these release notes together with the included RU/EN installation and manual-test instructions. No Thunderstore upload is part of this release.

Download **BuildWorks-0.19.330-alpha-test.zip** and **SHA256SUMS.txt** from this prerelease. ZIP size: **6,107,648 bytes**; SHA256: `5191EADC12008D5C7B9B495D8948FB5139771A6651234B80A00A0A65A5ABDAF7`.

Use a profile with working BepInEx 5 and check the tested host versions below. Close Valheim, back up the old BuildWorks plugin folder outside every plugins directory, and separately back up your existing configuration and blueprints. Merge the ZIP's BepInEx directory into the chosen profile/game folder, replacing all four supplied plugin files together: BuildWorks.dll, BuildWorks.Geometry.dll, YamlDotNet.dll and THIRD_PARTY_NOTICES.md. Keep one active BuildWorks installation. Preserve worlds, characters, configuration and blueprints; do not copy a QA profile or bridge. Start the selected modded profile and check for one BuildWorks 0.19.330 load in BepInEx/LogOutput.log. Repeat installation in the second PC's own profile. For removal/rollback, close the game and remove only the plugin folder or restore its complete backup; migrated data may need the matching pre-upgrade backup. Full instructions are inside the archive in INSTALL_EN.txt and INSTALL_RU.txt.

Controls are configurable; defaults: select a hammer piece, enter ordinary precision editing with F9, click and release a visible point to choose the pivot, and use G/R/S to move/rotate/scale. X/Y/Z constrain axes; numeric G is metres, R is degrees, S is a factor (0.75 = 75% of the current scale). Enter or a click applies the transform preview; actual construction still needs its separate placement confirmation and normal costs/permissions. Esc cancels the current transform; Ctrl+Z/Ctrl+Y undo/redo completed edits. In the ordinary F9 panel, Grid and World snap are independent toggles; Grid Y changes only the display layer and the step follows the translation step. Grid origin is fixed in world XYZ. Exact numeric input, native snap points and Shift free movement take priority. This world grid is separate from the blueprint editor grid. These are source-backed instructions; the game acceptance limits below still apply.







BuildWorks helps you capture buildings as blueprints, edit their individual parts, and construct real Valheim objects using normal resources and permissions.


## Start building

1. [Install, update, and protect your data](https://github.com/MaikiOS/BuildWorks/wiki/Installation).
2. [Your first blueprint: file or world capture → editor → construction](https://github.com/MaikiOS/BuildWorks/wiki/Quick-start).
3. [Personal catalogue, categories, Save As, and deletion](https://github.com/MaikiOS/BuildWorks/wiki/Catalog).
4. [Import, export, batch operations, and Share](https://github.com/MaikiOS/BuildWorks/wiki/Import-export).
5. [Missing parts and warnings](https://github.com/MaikiOS/BuildWorks/wiki/Missing-parts).
6. [Editor tools, axes, snapping, camera, and Undo](https://github.com/MaikiOS/BuildWorks/wiki/Editor).
7. [Select a building in the world](https://github.com/MaikiOS/BuildWorks/wiki/World-selection).
8. [Construction projects, materials, cancellation, and refunds](https://github.com/MaikiOS/BuildWorks/wiki/Construction-project).
9. [Server library and access controls](https://github.com/MaikiOS/BuildWorks/wiki/Server-library).
10. [Troubleshooting](https://github.com/MaikiOS/BuildWorks/wiki/Troubleshooting).

## What is verified?

A control in the interface does not prove that every building works. Payment and refunds have limited in-game evidence; the full multiplayer workflow is still under validation. Experimental chapters explain their limits next to the relevant steps. Preserving unknown source data does not restore an unknown model or behaviour.

Illustrations are identified by origin. Workbench images show real laboratory UI, not Valheim. The [historical v11 study](https://github.com/MaikiOS/BuildWorks/wiki/Visual-history) includes an older white mist that has been removed from the current game path. It is not a current gameplay demonstration.

[Future development](https://github.com/MaikiOS/BuildWorks/wiki/Development) · [Evidence and maintenance](https://github.com/MaikiOS/BuildWorks/wiki/Evidence) · [Media manifest](https://raw.githubusercontent.com/wiki/MaikiOS/BuildWorks/MEDIA_MANIFEST.json) · [Missing footage](https://github.com/MaikiOS/BuildWorks/wiki/MEDIA_PLAN)
