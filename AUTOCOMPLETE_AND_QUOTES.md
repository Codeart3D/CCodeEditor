# Autocomplete, insertion and quote behavior

This update keeps the WPF/RichTextBox editor and .NET Framework 4.5 target.

## Implemented

- Selecting a completion replaces the identifier at the caret (or the current selection), preserving text after the caret. Identifier scanning now includes underscores.
- The selected completion is syntax-colored synchronously with the existing language highlighter instead of waiting for the debounce timer.
- Suggestion list mouse selection is committed on mouse-up, after the ListBox has updated its selected item.
- Completion context is parsed from the text before the caret. The parser ignores quoted strings and comments and resets the active expression at parentheses, commas, semicolons and operators. This prevents a previous function argument or `for` clause from leaking into the next completion context.
- Member chains are passed in order to the existing `UpdateSubSuggestionList(List<string> part)` callback. For example, `myObject.` passes `["myObject"]`; `myObject.me` passes `["myObject", "me"]`; `call(first, second.` passes `["second"]`; `if (` and `for (` pass no stale expression context and use the base suggestion list.
- Typing a quote does not auto-insert its partner. If the caret is already immediately before the matching quote, typing it moves over that quote rather than inserting a duplicate. The programmer remains responsible for entering the closing quote.

## Callback contract

The callback receives the active member/expression chain only, not every token on the line. The consumer should resolve the chain from left to right and assign the resulting suggestions to `editor.SubSuggestions` during the callback. If the chain is empty or no context-specific list is produced, the editor falls back to its normal `Keywords` list.

## Manual regression checks

1. Type `myObject.` and verify the callback receives only `myObject`.
2. Type `myObject.me` and verify the callback receives `myObject`, `me` in that order.
3. Type `someCall(firstArg, secondObject.` and verify the callback receives only `secondObject`.
4. Type `for (int i = 0; i < count; i++)` and verify suggestions do not use `for`, `i`, or `count` as an object/member chain after each semicolon.
5. Type `if (` and verify no previous identifier is sent as the active member context.
6. Select a suggestion in the middle of an identifier with suffix text after the caret; verify only the identifier is replaced and the suffix remains.
7. Select a suggestion with Enter and with the mouse; verify its syntax color appears immediately.
8. Type `"` before an existing `"`; verify the caret skips over it and no second quote is inserted. Type a quote where none exists; verify only one quote is inserted.
- Completion is suppressed while the caret is inside a string or a comment on the current line.
