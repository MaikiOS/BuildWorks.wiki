# Select a building in the world

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/World-selection-RU)


**Updated 31 October 2026. Issued private alpha: 0.19.328.** This is not a public beta or a Thunderstore package. [Version and limits](https://github.com/MaikiOS/BuildWorks/blob/main/docs/ALPHA_0.19.328.md).

The internal 0.19.329 candidate has passed eight bounded native data checks. Four direct producer-profile checks (.blueprint/.vbuild) have passed independent review. Acceptance of 2.17 covers codec/profile data only in the internal 0.19.329 candidate. Strict player-state endpoints differ; the cause is not established. Inventory, source files and catalogue content hashes were preserved; the ordinary-save comparison covered metadata only. This run does not establish UI, world construction, new visual frames, networking or a cold-process test. The next requirement is 2.18; the 2.16 HOLD is unchanged. The .280 examples and 23 October captures describe their historical version; they do not validate 0.19.328 or the 0.19.329 candidate.




[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [First blueprint](https://github.com/MaikiOS/BuildWorks/wiki/Quick-start)

## Purpose and starting point

Capture saves a copy of loaded parts while leaving the original building in place. Stand near your accessible building and choose **SELECT IN WORLD**. The source starts in volume mode; installed builds may lag behind current changes.

## Steps

1. Drag LMB to define the area. Look down onto the horizontal plane; the diagnostic hint limits a corner to 512 m away.
2. Check the displayed plane Y. **Bottom** and **Top** are offsets relative to this plane, not automatically relative to the ground. Bottom must not exceed Top.
3. Adjust both heights and select **Refresh selection**.
4. Read the selected count and unloaded-zone count. Inspect the paged list: [x] excludes an entry, [ ] restores it. The mode button switches to the screen rectangle: LMB/marquee selects visible pieces, Ctrl excludes them.
5. After changing area/heights, refresh before manual changes or saving. Trust the actual list, not just the coloured frame.
6. Use **SAVE SELECTION**, enter a name, then find the card in BLUEPRINTS and inspect it in the editor.

**Expected result:** a copy of selected available parts. The original objects are neither moved nor removed.

## Limits and common failures

Capture does not force distant zones to load or guess their contents. If a boundary/limit check fails, reduce the volume and refresh; the previous selection may remain. Container/stand capture failures require checking access, busy state, and supported contents.

Basic capture has earlier acceptance, but coordinate/height issues were reported later. Existing-volume resizing, handles, and intersection rules are under further validation. Lower-corner resizing is included in installed .280, but its in-game acceptance remains open. No completed all-side gizmo or invented centre/corner inclusion rule is promised here.

**Missing upper floor:** check plane Y, relative Top, loaded zones, and the actual list. Refresh before saving, keep a separate variant, and compare it with the original.

Source321 lower-corner resizing preserves heights and manual inclusion/exclusion in CPU checks and is now installed in .280. The limited editor/import native run did not verify resizing in Valheim.
