# px-to-em

Small Go CLI that bulk-converts `px` values to `em` in `.scss` and `.html` files.

## Why

Built as a practical tool for a real client Angular responsive-layout fix. Below ~400px the layout needed to fall back to `em` units (tied to `vw`) to stay readable/unbroken; this tool handled the bulk `px` → `em` conversion so the stylesheet changes didn't have to be done by hand.

This was an early practical Go utility (2022), kept as-is.

## How it works

- Prompts for a folder path.
- Recursively scans the folder.
- Processes files with `.scss` or `.html` extensions.
- Finds pixel values (e.g. `16px`) and converts them to `em`.
- Skips very small values (`<= 2px`, controlled by `MinimumTolerance`).
- Rewrites the files in place.

Conversion formula:

```text
em = px / 15.2
```

The result is formatted to 2 decimal places (e.g. `16px` → `1.05em`).

## Usage

```bash
go run .
```

Then enter the target folder path when prompted.

To build a binary:

```bash
go build -o px-to-em .
./px-to-em
```

## Notes / limitations

- Simple heuristic converter (not a full CSS parser).
- Fixed divisor (`15.2`) and tolerance (`2px`) are constants in `main.go`.
- Converts `px` only.
- Rewrites matching files in place — use on a copy or a versioned folder.
- Directory traversal/path joining in `reader.go` uses `\` (Windows-style), so path handling is currently Windows-oriented.
- No automated tests.

## Status

Small 2022 utility, kept as-is.
