# Missing parts and warnings

**Development source .371:** [current controls, building, blueprints, dependencies, roadmap and evidence](https://github.com/MaikiOS/BuildWorks/wiki/Source-0.19.371). Public installable release: [alpha .330](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha). Older content below describes earlier versions unless noted.

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Missing-parts-RU)

**Installable alpha: 0.19.329.** [Download and release notes](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.329-alpha). The original 2 November ZIP is unchanged; its internal “private test candidate” wording describes its manual-test origin. This is an alpha prerelease; beta follows completion of the full agreed goal. No Thunderstore upload is included.







[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [Editor](https://github.com/MaikiOS/BuildWorks/wiki/Editor)

## Purpose and starting point

A missing prefab remains a record with its position, rotation, and scale. You can locate it and create your own replacement. Open the incomplete blueprint and use Save As to protect the original variant first.

## Locate and replace

1. Enable the missing-parts filter in the object tree and select one missing record.
2. If local dimensions are known, use its transformed bounds as a guide. If they are unknown, the marker is symbolic: a model's origin need not be its centre.
3. Add available parts from the catalogue, then select them together with one missing record.
4. Choose **ALIGN** and inspect the preview. Copies of your parts appear at the missing record; both originals and the missing record remain.
5. Use **REPLACE** if you also want that one missing record removed. Esc cancels the preview; Ctrl+Z undoes a completed operation in one step.
6. Inspect the placement and save. Unknown dimensions require manual adjustment.

**Expected result:** your own construction occupies the missing part's location. The bounds are not a reconstructed model. There is no arbitrary substitution based on a similar name.

## Make a separate copy without missing parts

During import review, explicitly choose a copy without missing records if appropriate. Inspect what will be excluded: a roof or support may disappear. The original remains unchanged. If no available parts remain, empty conversion is refused.

| Situation | What to do |
| --- | --- |
| A part is absent from the current hammer | Check mod dependencies, availability, or an explicit replacement; import does not install mods |
| Dimensions are unknown | Use the recorded origin/rotation, then adjust manually |
| Data is archived but behaviour unsupported | Retain the full document; do not expect unknown state to be restored |
| Contents or administrative properties | Check separate options and permissions; an archive grants no free items |

**Common confusion:** ALIGN leaves the missing record in place by design. REPLACE removes it. The known migration `wood_wall_roof → wood_wall_roof_a` is not a general similar-name search.

**Limit:** individual import/alignment cases have been accepted, not the entire external corpus or every native part.
