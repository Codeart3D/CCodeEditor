# Visual Studio-style Enter indentation

The normal Enter key now uses `InsertIndentedNewLine()` instead of invoking the full-document formatter.

Behavior:
- Copies the leading spaces/tabs from the current line to the new line.
- Adds one indentation level when the text before the caret ends in `{`.
- When the caret is between `{` and `}`, creates an indented blank line and keeps the closing brace aligned with the opening brace.
- Uses the existing RichTextBox paragraph-break command so the editor keeps its normal document structure.
- Does not run `FormatCode()` for an ordinary Enter keypress.

Indent unit:
- If the current line uses tabs, one tab is added.
- Otherwise, four spaces are used as the default indentation unit.

Ctrl+Enter retains its existing `InsertEmptyLine` behavior. Explicit formatting remains available through Ctrl+K.

## Test cases

1. `if (ready) {` followed by Enter: caret should move to the next line one indentation level deeper.
2. `if (ready) {}` with the caret between the braces followed by Enter: an indented blank line should appear, with `}` aligned to the opening brace.
3. Enter on an already-indented statement: the new line should inherit the same indentation.
4. Enter on an unindented line: the new line should remain unindented.
5. Press Enter with a selection: the selection should be replaced by a paragraph break and the new line should inherit indentation.

The project targets .NET Framework 4.5. Compilation still needs to be verified in Visual Studio because this environment does not include MSBuild or the .NET Framework targeting pack.
