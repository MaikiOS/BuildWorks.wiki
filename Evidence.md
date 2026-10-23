# Evidence and wiki maintenance

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Evidence-RU)


[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [Capture plan](https://github.com/MaikiOS/BuildWorks/wiki/MEDIA_PLAN)

## Version boundary

Prepared from the local BuildWorks tree on 23 October 2026. The inspected installed DLL reports **0.19.280.0**; its SHA-256 matches the frozen checkpoint324 manifest. All **1,138 English translation rows** match the embedded DLL resources. Embedded translation rows were read without executing the plugin. This documentation worker did not launch Valheim, Unity, or multiplayer; the coordinator separately ran limited native editor/import QA.

A control's text establishes its label, not that every operation is accepted. Source321 volume resizing and source322 detailed batch-export results/pointer fixes are included in installed .280. Resizing and ordinary physical-pointer behaviour remain unaccepted; detailed export receipts still have CPU evidence only. The source323 peer endpoint has no connected runtime/client/UI and is not a working direct player-transfer feature.

## Sources used

Paths in this table are relative to the source repository, not links to files bundled in the wiki. Original documents may be in Russian; all guide prose and control labels here are English.

| Area | Source and evidence boundary |
| --- | --- |
| Scope/status | AGENTS.md, PROJECT_CONTRACT.md, docs/GOAL_FULL_RU.md, LIVE_CHECKLIST_RU.md, CURRENT_STATUS_RU.md |
| Installation/data | docs/INSTALL_RU.md; package-specific compatibility still applies |
| Catalogue/editor | docs/CONTROLS_RU.md and src/BuildWorks/Translations/English.tsv; older FEATURES_RU.md describes .206 and is superseded where current status differs |
| Import/export | BlueprintExchangeBatchView.cs, English.tsv, historical IMPORT_FLOW_180_RU.md, IMPORT_CATEGORIES_181_RU.md, SHARE_FILES_182_RU.md |
| Missing parts | docs/MISSING_PART_REPLACEMENT_RU.md; limited accepted cases, not the full corpus |
| Capture | WorldSelectionHud.cs, WorldBlueprintVolumeSelection.cs, PrecisionPlacementSession.cs; resize is installed in .280 but native acceptance remains open |
| Projects | English.tsv project.* and current status: limited native Wood/refund/restart evidence, not newly reproduced here |
| Server | SERVER_LIBRARY_PANEL_RU.md and English.tsv server.*; host+remote still open |
| Future | ROADMAP_RU.md and EARTHWORKS_BOUNDARY_RU.md; confirmed boundary is distinct from draft interaction/storage details |
| Media | MEDIA_MANIFEST.json; actual local files and explicit laboratory/historical status |

## Evidence levels

The coordinator reports that the limited .280 native run checked import-result routing for three documents plus one skipped file, Back-to-review, and preservation of the editor draft/Undo/Redo. The native summary confirms matching bridge-visible inventory fields (full customData, native packages, and quality were not verified) and verified restoration of three bridge files. Two failed diagnostic field probes are retained in that report; this is not a clean whole-module PASS. The editor-draft capture was black and is excluded from this wiki. Ordinary mouse use, complete visual scope, and multiplayer remain unverified.

Sources: `artifacts/checkpoint-324/candidate-manifest.json`, `localization.log`, `native-summary.json`, and `ValheimQA/artifacts/20261023-104053/bepinex.log`/`restore.json` (the latter paths are from the profile workspace). The initial checkpoint324 text still said the game result was pending; the later coordinator report and native artifacts are kept distinct from that earlier state.

Source, automated CPU/Workbench checks, installed DLL, Valheim state, rendered image, owner acceptance, and host+remote are separate levels. This wiki does not turn an old PASS into proof for a newer build.

The images were inspected; the historical GIF was inspected through a six-frame contact sheet, not every frame or the complete recovery. Media hashes and sources are recorded. Current in-game footage remains missing. Publication of documentation is not acceptance of the mod.

## Maintaining the bundle

1. Identify the target installed/released version and current evidence before changing availability claims.
2. Add a chapter with purpose, starting state, steps, expected result, limits, and a common failure.
3. Keep Home and _Sidebar in sync. The portable bundle uses relative `.md` links.
4. Inspect each new image and update the manifest with source, date/version, evidence, and currency. A GIF needs a still and a text explanation.
5. Run the supplied local validator before publishing. It checks file targets, alt text, media signatures, and hashes; it does not reproduce the game workflow.

The publication bundle has separate GitHub Wiki URLs while the portable copy retains local links. GitHub's documented Markdown wiki link format is a full wiki-page URL: [Editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content).

Historical laboratory images must stay explicitly identified. Never replace missing gameplay footage with an unlabeled prototype or generated UI screenshot.

## Current visual and input limitations

Checkpoint324 does not verify exact first-card focus, the hammer import entry, review Back during inspection/preparation, volume resizing, or all timing/reload cases. The black editor-draft image is excluded. Logs contain ReadPixels outside drawing frame and LiberationSans SDF/missing Font Asset warnings affecting Exchange labels. Read-only FONT_324_REVIEW found 64 font warnings and a likely active-Awake-before-font-assignment cause. The inspected native Valheim font template was nonempty, but final Exchange label fonts/materials/meshes were not sampled. Neither a regression nor persistent final null-font state is established; these warnings do not replace final visual validation, and inspect text alone does not prove readable labels. No error-free or complete visual acceptance is claimed.

Font review source: `artifacts/parallel-release-20261023/FONT_324_REVIEW.md`. Its initialization-order explanation remains an inference, not a newly tested production fix.
