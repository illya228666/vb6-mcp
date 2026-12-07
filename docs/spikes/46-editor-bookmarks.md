# Spike 46 — Editor bookmarks

The command-bar dump from spike 2 lists **Edit > Bookmarks > Toggle Bookmark** as ID 2525. We tested that ID through the built add-in in the German VB6 IDE. In the Basic fixture, the installed MCP server sent a `BOOKMARK` request for line 8 of `modMath`. `debug_where` reported the expected module and line, and a screenshot showed the cyan editor marker. A second request removed that marker. A request for line 9 placed it on the next statement.

VBIDE exposes the code selection and the command, so the add-in can select a line and execute the command within the same request. It returns that the command executed. The glyph is visible in the editor, and VBIDE does not expose the resulting bookmark state. The tool brings the target code pane into use, just as selecting it in the editor does.

The server uses the existing IDE ownership check and audits the operation. The new fixed verb leaves the deferred debug command allow-list unchanged.
