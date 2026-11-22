# Import, export, and Share

**Development source .371:** [current controls, building, blueprints, dependencies, roadmap and evidence](https://github.com/MaikiOS/BuildWorks/wiki/Source-0.19.371). Public installable release: [alpha .330](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha). Older content below describes earlier versions unless noted.

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Import-export-RU)

**Installable alpha 0.19.330.** [Download the archive and read the release notes](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha).

The status page lists the verified planner and Innangard import and capture cases. The steps below cover Unbound file exchange. [Verified formats](https://github.com/MaikiOS/BuildWorks/blob/main/docs/CURRENT_STATUS.md).




## Current profiles and losses

<a id="unbound-vtbp"></a>

### Import and export with Unbound

1. Open **Import file** in the hammer or editor catalogue and select a `.vtbp` file. In the review, check the parts and any warnings about data that BuildWorks can only preserve. Confirm to add the blueprint to your library.
2. Open the blueprint in the editor and choose **Save As**. Give the copy a distinct name and reopen it from the library for later edits.
3. Open **Export file**, select **Unbound vtbp 2**, review the result and confirm. Use `.buildworks.json` for BuildWorks and `.vtbp` for Unbound. If the `.vtbp` export is blocked, the review gives the reason. You can save a full copy separately in BuildWorks format.

These commands were checked against the .330 source. Construction, equipment return and reloading in game still need verification for this workflow.




[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [Missing parts](https://github.com/MaikiOS/BuildWorks/wiki/Missing-parts)

## Purpose and starting point

Import makes a working copy; export transfers a saved document. Use files you have permission to use, and save edits before exporting. Conversion does not grant redistribution rights to another author's library or extracted game assets.

## Import one file

1. Open **Import file** from the hammer or editor catalogue.
2. Browse to a file or enter its full path. Internal `.buildworks.json`/ZIP and declared `.blueprint`/`.vbuild` dialects are supported. An extension alone does not prove that every dialect is supported. OBJ/FBX/glTF and terrain transfer are outside this module.
3. Read the review of parts, missing records, and contents options. Unknown data can be archived without restoring its behaviour.
4. Keep source categories or choose an existing/new common category. Reviewing alone does not change the library.
5. Select **Confirm import**. Wait through the stages; elapsed seconds are not an estimated completion time.
6. Inspect the result card. If the single-file background operation continued after the window closed, find its result in the catalogue when it finishes.

**Expected result:** a separate managed import; the original stays unchanged. Importing does not build a house or grant resources.

## Import a group

1. Select **Choose group**, then mark files. The current limit label specifies 1–32 files/blueprints and up to 64 MiB of source data in total.
2. Review the group, then open **Documents and categories**.
3. Deselect unwanted documents and set individual categories if needed. **Src** restores the source category; an empty field inherits the common/source category. Select **Apply selection**.
4. Check the final composition and intended catalogue result, then confirm. Read skipped-file diagnostics: a selected path does not necessarily produce a document.

The group is committed as one archive. Closing before the write cancels the batch; an already published archive remains. This differs from single-file background import. Installed .280 has limited native evidence for routing the import result from three documents plus one skipped file, returning to review with Back, and preserving the editor draft/Undo/Redo. This does not accept every batch, a full restart workflow, ordinary mouse interaction, or visual presentation.

## Export one blueprint

1. Choose a saved card and open **Export file**.
2. Set format, name, and folder. Choose **BuildWorks JSON** or **ZIP + BuildWorks** for the full document.
3. For PlanBuild, read the loss review; its final button is **Export with losses**. Ordinary export uses **Confirm export**. Retain the full BuildWorks copy.
4. Check the reported output path. Existing files are not automatically overwritten.

## Export a group

Enable **Choose group** in the export window, mark saved cards, review the selection, and confirm. Group export uses a full BuildWorks ZIP, not every foreign format. Check the output path and selected documents. A detailed result listing each document's name/category/ZIP entry was added in source322 and is included in installed .280. Export receipt correctness has CPU evidence; the limited native import run is not a native export acceptance test.

## Send a file to another player

1. Save your variant, then select **Share** in either catalogue.
2. Use **Copy path** or **Open folder**.
3. Send the indicated `.buildworks.json` yourself. The recipient uses Import file and reviews the contents.

**Expected result:** a file containing the saved version. This does not publish it to the server and is not direct in-game player transfer; that workflow remains unfinished.

**Common failure:** the file was saved but the catalogue did not refresh. Use **Refresh catalogue** instead of importing again. If the portable file failed, retry Share without creating a new card. The share folder may not exist before the first save/share and is not an automatic import source.

Visual limitation324: the black capture is excluded and Exchange font warnings remain under investigation. Readable labels and a final null-font state cannot be inferred from inspect text alone. Exact first-card focus, hammer import, and Back during asynchronous inspection/preparation remain open.

At checkpoint324, the font review found a nonempty template and a likely Awake-before-assignment cause for 64 warnings; final Exchange font/mesh was not sampled then. [Capture325 below](#capture325) now verifies the sampled fonts/materials and visible text in this one state. Other states, complete readability, and regression claims remain open.

<a id="capture325"></a>

## Current interface capture

![Actual BuildWorks editor or import review in Russian UI](https://raw.githubusercontent.com/wiki/MaikiOS/BuildWorks/media/import-review-native-280-ru.png)

*Real .280 import review, Russian UI: three documents and one deliberately invalid skipped file. Controlled native camera/Canvas composition, not an OS screenshot. Confirm import was not pressed for this capture; it does not prove a new archive or completed import.*
