# Type Trace

Paste a long TypeScript error and read it from the other end: the root cause first, the property path that leads to it, and long types folded down until you ask for them.

**Live:** https://thiraphat-ps-dev.github.io/type-trace/

One HTML file. No build step, no dependencies, no network requests.

## What it does

TypeScript reports an assignability error as a chain. The first line names the two outer types, each indented line goes one step further in, and the line that says what is actually wrong comes last. Type Trace turns that chain around.

- **Root cause first.** The deepest line of the chain is shown at the top as "Got" and "Expected".
- **The path to it.** Lines such as `Types of property 'status' are incompatible` are collected into a path, for example `parameter input › draft.body`.
- **Folded types.** A long object type is shortened to its first members. Click it to see the whole type, laid out one member per line.
- **Overloads side by side.** For "No overload matches this call", each overload gets its own root cause.
- **Missing properties as a list.** The names from "is missing the following properties" are shown as separate chips.
- **The full chain is still there.** It sits under each error, numbered by level, with the path to the root cause marked.

## Input it understands

- `tsc` output, plain (`file.ts(12,5): error TS2322: …`) and `--pretty` (`file.ts:12:5 - error TS2322: …`), including source lines and related locations
- Build logs that wrap the same message, such as a `Type error: …` line under a `./file.tsx:12:9` line, with the code frame
- Text copied from an editor hover, which has no location and ends in `ts(2322)`

Lines that do not look like part of a TypeScript error are ignored, so you can paste a whole terminal log.

## Limits

- It reads the error text only. It does not run the compiler and never sees your code, so it cannot say more than the compiler already did.
- When TypeScript shortens a type itself (`... 12 more ...`), the missing part is not in the text and cannot be recovered.
- The message formats are not a stable API. The patterns were checked against TypeScript 6.0 output and may need changes for other versions.
- Messages are matched in English. Localized compiler output is shown as a chain but without the root cause summary fields.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4183
```

## License

MIT
