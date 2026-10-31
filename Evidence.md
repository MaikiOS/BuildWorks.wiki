# Evidence and wiki maintenance

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Evidence-RU)

**Known issue in alpha 0.19.328:** 27 producer prefab names differ in letter case from the native registry. This is not fixed in the issued package; review missing parts on import. The correction and successful 251/502-part catalogue checks belong only to the internal 0.19.329 candidate. Eight bounded native data checks are accepted for that candidate. Four direct producer-profile checks (.blueprint/.vbuild) have passed independent review. Acceptance of 2.17 covers codec/profile data only in the internal 0.19.329 candidate. Gameplay sections 3–13 and multiplayer remain open.



**Updated 31 October 2026. Issued private alpha: 0.19.328.** This is not a public beta or a Thunderstore package. [Version and limits](https://github.com/MaikiOS/BuildWorks/blob/main/docs/ALPHA_0.19.328.md).

The internal 0.19.329 candidate has passed eight bounded native data checks. Four direct producer-profile checks (.blueprint/.vbuild) have passed independent review. Acceptance of 2.17 covers codec/profile data only in the internal 0.19.329 candidate. Strict player-state endpoints differ; the cause is not established. Inventory, source files and catalogue content hashes were preserved; the ordinary-save comparison covered metadata only. This run does not establish UI, world construction, new visual frames, networking or a cold-process test. The next requirement is 2.18; the 2.16 HOLD is unchanged. The .280 examples and 23 October captures describe their historical version; they do not validate 0.19.328 or the 0.19.329 candidate.

## Current evidence and media

The [alpha 328 matrix](https://github.com/MaikiOS/BuildWorks/blob/main/docs/ALPHA_0.19.328.md) separates source/Workbench/native/owner/network. R14g is a one-woodwall callback smoke, not a native colour frame. Native .280 and older Workbench images keep their original version/method. No new native frames/GIFs; private author archives/component state are not published. Full network/module acceptance remains open.

## Historical source snapshot23October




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

The images were inspected; the historical GIF was inspected through a six-frame contact sheet, not every frame or the complete recovery. Media hashes and sources are recorded. Current .280 editor/review images are provided below; gameplay construction footage remains missing. Publication of documentation is not acceptance of the mod.

## Maintaining the bundle

1. Identify the target installed/released version and current evidence before changing availability claims.
2. Add a chapter with purpose, starting state, steps, expected result, limits, and a common failure.
3. Keep Home and _Sidebar in sync. The portable bundle uses relative `.md` links.
4. Inspect each new image and update the manifest with source, date/version, evidence, and currency. A GIF needs a still and a text explanation.
5. Run the supplied local validator before publishing. It checks file targets, alt text, media signatures, and hashes; it does not reproduce the game workflow.

The publication bundle has separate GitHub Wiki URLs while the portable copy retains local links. GitHub's documented Markdown wiki link format is a full wiki-page URL: [Editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content).

Historical laboratory images must stay explicitly identified. Never replace missing gameplay footage with an unlabeled prototype or generated UI screenshot.

## Current visual and input limitations

Checkpoint324 does not verify exact first-card focus, the hammer import entry, review Back during inspection/preparation, volume resizing, or all timing/reload cases. The black editor-draft image is excluded. Logs contain ReadPixels outside drawing frame and LiberationSans SDF/missing Font Asset warnings affecting Exchange labels. Read-only FONT_324_REVIEW found 64 font warnings and a likely active-Awake-before-font-assignment cause. At checkpoint324 the inspected template was nonempty, but final Exchange label fonts/materials/meshes were not sampled. [Limited capture325 below](#capture325) now verifies the sampled fonts/materials and visible glyphs for its two specific states; other states remain open. Neither a regression nor persistent final null-font state is established; these warnings do not replace final visual validation, and inspect text alone does not prove readable labels. No error-free or complete visual acceptance is claimed.

Font review source: `artifacts/parallel-release-20261023/FONT_324_REVIEW.md`. Its initialization-order explanation remains an inference, not a newly tested production fix.


<a id="capture325"></a>

## Limited native capture325

Two actual running .280 UI states are now available: the two-wall editor and an import review with three documents plus one deliberately invalid skipped file. They use controlled composition of full-size editor-camera rendering and the actual Canvas, with a same-region copy; they are not OS/backbuffer screenshots. Camera rect/projection and Canvas corners were restored; reentry was [1,1,1]. Source metadata and original pixels were inspected. The import capture did not press Confirm or create a new archive.

The review samples 24 Exchange text records, including Choose, Original, and Documents and categories, with nonempty font/material and positive character counts for those named controls. This is bounded evidence for the captured state, not acceptance of every label, physical mouse interaction, a complete import/build/reload cycle, or multiplayer. Earlier black324 and wrong-inset115236 images remain excluded. The historical Workbench picture remains historical.

The coordinator reports normal quit and verified bridge restoration; this worker checked image/metadata hashes and inspected pixels. Independent CAPTURE_325_NATIVE_REVIEW passed for these two specific images, capture restoration, and subsequent cleanup/file audit. For the sampled controls in these states, nonempty font/material and visible glyphs are now evidenced; this does not close every label, end-of-scroll, resolution, or renderer case. Technical JSON, identities, logs and saves are not bundled.
