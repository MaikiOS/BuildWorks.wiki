# Server library and player exchange

**Development source .371:** [current controls, building, blueprints, dependencies, roadmap and evidence](https://github.com/MaikiOS/BuildWorks/wiki/Source-0.19.371). Public installable release: [alpha .330](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.330-alpha). Older content below describes earlier versions unless noted.

**English** | [Русский](https://github.com/MaikiOS/BuildWorks/wiki/Server-library-RU)

**Installable alpha: 0.19.329.** [Download and release notes](https://github.com/MaikiOS/BuildWorks/releases/tag/v0.19.329-alpha). The original 2 November ZIP is unchanged; its internal “private test candidate” wording describes its manual-test origin. This is an alpha prerelease; beta follows completion of the full agreed goal. No Thunderstore upload is included.





[Home](https://github.com/MaikiOS/BuildWorks/wiki/Home) · [File sharing](https://github.com/MaikiOS/BuildWorks/wiki/Import-export)

**Validation boundary:** the panel and in-process checks exist; host+remote, live permission refusals, reconnect, and restart are not yet accepted. New offer/receipt foundations in source do not mean direct player transfer is connected. Use **Share** files for ordinary exchange.

## Purpose and starting point

An administrator prepares a library visible to all players or administrators. A connected library is required, and BuildWorks must be present on the server. A personal copy does not grant permission to republish another author's work.

## Player: obtain a personal copy through the panel

1. Select **Server** in the exchange panel, then **Refresh**.
2. Choose an available entry and inspect its name, category, part count, revision, and publisher.
3. Select **Get a personal copy…** and wait for verification.
4. Review missing parts and contents, then confirm **Save personal copy**.
5. Find it in your personal catalogue. This does not start construction, change resources/world objects, or replace an unsaved editor document.

**Expected result of the implemented path:** a personal document with its own ID and provenance. Delivery/persistence over a real connection remains a separate acceptance check.

## Administrator: prepare publication

1. Save and select the local blueprint before opening a server operation.
2. Use **Publish selected local** or **Update selected server**. Choose visibility and review the document/revision.
3. Confirm the server operation after review. Cancelling preparation before submission publishes nothing.
4. Refresh after the response. Stopping the wait does not undo an already committed server request: refresh before deciding to retry.

**Delete from server** requires server permission and confirmation; personal copies and built objects remain. A local role cannot grant server authority. These are existing controls for prepared QA, not a claim that a public server deployment has passed acceptance.

**No connection:** close the window and check server installation/versions with its administrator. After a timeout or error, refresh before repeating a modifying command.

The peer endpoint in source323 remains CPU-only; runtime/client/UI are not connected. This chapter does not promise working direct player transfer or a recipient interface.
