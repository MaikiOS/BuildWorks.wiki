# Editor tools, axes, snapping, and camera

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Editor-RU)


**Updated 31 October 2026. Issued private alpha: 0.19.328.** This is not a public beta or a Thunderstore package. [Version and limits](https://github.com/MaikiOS/BuildWorks/blob/main/docs/ALPHA_0.19.328.md).

The internal 0.19.329 candidate has passed eight bounded native data checks. Four direct producer-profile checks (.blueprint/.vbuild) have passed independent review. Acceptance of 2.17 covers codec/profile data only in the internal 0.19.329 candidate. Strict player-state endpoints differ; the cause is not established. Inventory, source files and catalogue content hashes were preserved; the ordinary-save comparison covered metadata only. This run does not establish UI, world construction, new visual frames, networking or a cold-process test. The next requirement is 2.18; the 2.16 HOLD is unchanged. The .280 examples and 23 October captures describe their historical version; they do not validate 0.19.328 or the 0.19.329 candidate.

## Alpha328 controls

**5.8 — copy while dragging.** Select a piece or group, hold **Alt**, then drag a Move gizmo arrow or plane handle. A real movement previews a copy from the original pose; the original stays still. Holding Alt or clicking without movement must not create a copy/history entry. Release LMB to commit once; **Esc** cancels. Check **Ctrl+Z/Ctrl+Y** for Undo/Redo. See [Controls](https://github.com/MaikiOS/BuildWorks/blob/main/docs/CONTROLS.md). Targeted Unity input and earlier isolated native X/XY gestures were checked; full native group/axis coverage, save/reopen, metadata/focus and the full copy/storage corpus remain open. An existing screenshot shows a preview, not a completed native copy.

**5.7 — optional structural estimate.** Open **Display → Check structural support**; it starts **off**. Set **Ground level Y (m)** yourself: default0, negative and fractional values allowed. The chosen flat ground stays fixed during edits/Undo/Redo and does not reshape world terrain. Blue means maximum support; red can still meet the minimum and does not by itself mean certain collapse. Grey/Unknown means unverified, not safe. Read the selected support/minimum/source or uncertainty reason in the panel. Editing and saving remain available; Valheim separately validates the actual construction site, payment and permissions.

The accepted R14g native smoke used one real woodwall/profile100max/10min: Y0→−20→0 produced support100→0→100 without changing document revision. It used UnityEvent/TMP callbacks and a setter for those controls, not physical mouse/text entry. No final native colour screenshot, new structural cold-process run, multiplayer/host+remote, large-blueprint performance or full module acceptance is claimed. The 8 ms scheduling budget is soft, not a maximum frame-time guarantee. Missing/unsupported data remains Unknown. If a test fails, send a fresh BepInEx/LogOutput.log, game/mod versions, the blueprint and exact context; retain normal costs and permissions.




[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [Saving](https://github.com/MaikiOS/BuildWorks/wiki/Catalog)

## Purpose and starting point

The editor changes a document in a separate viewport: its temporary parts are not yet built in the world. Open your variant, select a part with LMB, and press F. Finish typing in a text field before using shortcuts. The footer shows actions available in the current mode.

## Move, rotate, and scale

1. Press **Ctrl+2** for the gizmo: drag its arrows/rings with LMB. Alt+arrow drag copies while moving.
2. Use **G** for temporary Move, **R** for Rotate, or **S** for Scale.
3. Constrain with **X/Y/Z**. Repeating the active axis switches world/local coordinates. In G/S, X followed by Z selects XZ; R rotates around one axis. Shift+axis excludes that axis for a movement plane.
4. Enter exact values in Tool Parameters. Positive component scale is supported from 1–1000%; **Keep proportions** controls linked sizing.
5. Enter/LMB confirms, Esc precisely cancels the preview, Ctrl+Z undoes a completed action, and Ctrl+Y redoes it. Save with Ctrl+S or create a separate variant.

![Historical Workbench editor showing the gizmo, transform fields, object tree, and shortcut footer](https://raw.githubusercontent.com/wiki/MaikiOS/BuildWorks/media/transform-workbench.png)

*Real UI Workbench capture, 16 October 2026, 1280×720. Controls are in English; original sample object names are retained. This laboratory image does not prove current Valheim placement or reload behaviour.*

## Surface movement, anchors, and snapping

G looks for a real surface on another part, excluding selected parts; without a hit it cannot confirm. P explicitly selects the screen plane. On a surface, Q/E changes the source snap point and the wheel changes rotation. Hold N to temporarily ignore the assigned placement support.

The transform pivot and placement anchor are different settings. A saved free anchor is an independent object; temporary A/B points are not a substitute. For unexpected rotations, check axes and anchors first. Normal world auto-snapping and the composite/editor path differ; one good joint does not verify every rotated prefab.

## Camera

| Action | Controls |
| --- | --- |
| Orbit | MMB drag |
| Pan | Shift+MMB drag |
| Zoom | Wheel; Ctrl+wheel during placement/surface movement |
| Free look and flight | Hold RMB; WASD and Q/E, Shift for faster movement |
| Frame selection / all | F / Home |
| See through occluding parts | F7 |

Use **Camera → Inside the building** for interior work. See-through temporarily removes obstructing unselected editor parts; it does not change saved visibility, materials, or the world.

## Selection, visibility, and repetition

Ctrl/Shift+LMB changes the selection; A/Ctrl+A selects all, Ctrl+G groups, and Ctrl+D duplicates. H hides the selection, Shift+H isolates it, Ctrl+H shows everything except it, and Alt+H reveals all.

Ctrl+1/2/3/4 selects Select/Gizmo/Array/Contour. Space opens the tools menu; F3 opens search. Array repeats a part/group; Contour follows a connected support chain. Choose a mode, review count/spacing in the preview, confirm, and save. A persistently editable Array operation remains future work: existing copies do not promise that link.

**Expected result:** a completed operation creates one history step; cancellation restores the document.

**Common mistake:** a short stationary MMB click removes the hovered unlocked part in the relevant modes; MMB dragging orbits. Delete removes the hovered part while placing and selected parts otherwise. Undo an accidental removal, then check the mode.

**Limit:** viewport pointer wrapping still needs edge/focus/window regression coverage. The pending-warp confirmation fix from source322 is included in installed .280, but ordinary physical-mouse acceptance is still open. The limited native editor/import checks do not close pointer-edge, focus, or visual acceptance.

## Current interface capture

![Actual BuildWorks editor or import review in Russian UI](https://raw.githubusercontent.com/wiki/MaikiOS/BuildWorks/media/editor-native-280-ru.png)

*Real .280 editor, Russian UI, controlled composition of the actual editor camera and Canvas. Not an OS/backbuffer screenshot. It shows this two-wall editor state, not mouse-driven construction, payment, persistence, or multiplayer.*
