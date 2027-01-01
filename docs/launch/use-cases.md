# Five ways to use Findlet

These are practical scenarios for the native design. Check the [README](../../README.md) for platform requirements and verified behavior. The [offline exercise](index.html) covers one concept independently.

## 1. Plan a notes collection

Count the intended files and estimate their combined size. The limits are 2,000 documents, 2 MiB per file and 100 MiB total. Use the planner for a rough estimate, then review the actual corpus separately, including format, folder, depth and traversal restrictions.

## 2. Find a project note by keyboard

With the required local runtime set up, explicitly choose a small local notes folder and rebuild. Open the panel with Control–Option–Space, enter a known term and select a result using the keyboard. Use Return to open the original.

## 3. Disambiguate similar filenames

When two folders contain similarly named documents, use Reveal in Finder on a result. Confirm the location before opening or editing the original in its own application.

## 4. Handle a failed rebuild

If an invalid UTF-8 document prevents a rebuild, inspect the reported problem. Keep the prior complete generation while addressing the input issue. Rebuild explicitly and confirm the new generation before relying on changes.

## 5. Retire a project folder

Remove the folder from the selected set and rebuild to search only the remaining scope. When retiring the whole index, use Forget index. Check that the source documents and separate runtime installation remain in place.

[Product contract](../../docs/specs/local-search.md) · [Contributing](../../CONTRIBUTING.md) · [MIT](../../LICENSE)
