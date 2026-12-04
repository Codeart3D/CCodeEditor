# CCodeEditor performance patch

This patch keeps the existing WPF `RichTextBox` editor and targets .NET Framework 4.5. It does not add NuGet dependencies or replace the editor control.

## Changes in this pass

- Increased the editor's formatting debounce from 10 ms to 120 ms so a burst of keystrokes is processed as one update instead of repeatedly triggering expensive document work.
- Moved line-array rebuilding out of the raw `TextChanged` handler and into the debounced formatting pass.
- Removed the full-document width measurement from the per-keystroke path. Horizontal extent is now measured once per formatting pass using the longest logical line, rather than formatting the entire multi-line document.
- Preserved tab characters during syntax highlighting; the previous code removed tabs from the cached source lines.
- Bounded the undo snapshot stack to the newest 50 entries to prevent unbounded retention of complete document copies.
- Clear redo history when the user makes a new edit after undoing.
- Fixed XML file detection (`.xml` includes the leading dot).
- Display file open/save exceptions in the editor's existing error area instead of silently swallowing them.
- Escape search text before passing it to Regex so ordinary searches containing regex metacharacters work as literal searches.
- Reset the line cache and pending debounce timer when clearing the editor.

## Important remaining work

The current syntax-coloring routines still rebuild RichTextBox document blocks. This patch reduces how often that expensive work runs, but it does not yet replace the renderer with true per-line incremental formatting. That is a larger change because the existing highlighter also handles CODA/shader/XML-specific token rules, multiline comments, color literals, search marks, caret restoration, and line-number bookkeeping. It should be implemented and tested separately to avoid breaking language behavior.

The project could not be compiled in this execution environment because MSBuild/.NET Framework build tools are not installed. The XAML and project XML files were parsed successfully. Please build the solution in Visual Studio targeting .NET Framework 4.5 and run the smoke tests below.

## Suggested smoke tests

1. Open a large CODA/shader file and type continuously; confirm syntax colors settle after typing pauses and the caret does not jump.
2. Type, undo, redo, then make a new edit; redo should no longer restore the abandoned branch.
3. Open an `.xml` file with mixed-case extension (for example `sample.XML`).
4. Search for literal text containing `.`, `*`, `[`, or `(`.
5. Save to a read-only or invalid path and confirm the error is shown in the editor.
6. Type tabs and verify they remain visible and are not removed during highlighting.
7. Test horizontal scrolling with one very long line and many short lines.

## Autocomplete and quote follow-up

See `AUTOCOMPLETE_AND_QUOTES.md` for the new completion-context parser, immediate syntax refresh after selection, safe replacement of the current identifier, and non-duplicating quote behavior.
