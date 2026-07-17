# List Compare

Compare two lists side by side — instantly find unique items, overlaps, and duplicates. 100% client-side, nothing ever leaves your browser.

🔗 **Live demo:** [https://listcomparer.online/]


## Features

- **Paste or upload** two lists (drag & drop supported)
- **List tools** — Split, Trim Spaces, Blanks, Dupes, Sort, Wrap, Upload, Swap, Clear
- **Comparison dashboard** — live counts for List A, List B, Shared (A ∩ B), Only in A, Only in B, plus a Venn diagram
- **Formatting options**
  - Case Sensitive toggle
  - Ignore Leading/Trailing Spaces
  - Ignore Extra Spaces
  - Ignore Leading Zeros
  - Sort results (No sort / A–Z / Z–A)
  - Case transform (Unchanged / UPPERCASE / lowercase)
  - Output format (Plain / Comma Separated / JSON Array)
- **Results panels** — Only in List A, Only in List B, Shared (A ∩ B), Union (A ∪ B)
  - Per-panel search/filter
  - Copy to clipboard
  - Download as `.txt`
  - Move items back into List A / List B
- **Visual side-by-side diff** view with shared/unique highlighting
- **Local processing guaranteed** — all computation happens client-side; lists are never transmitted over the network

## Tech Stack

- HTML5
- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- Vanilla JavaScript (no framework, no build step)

## Getting Started

No installation or build step required.

```bash
git clone https://github.com/your-username/list-compare.git
cd list-compare
```

Then just open `index.html` in your browser:

```bash
open index.html      # macOS
start index.html      # Windows
xdg-open index.html   # Linux
```

Or serve it locally:

```bash
npx serve .
```

## Project Structure

```
list-compare/
├── index.html   # Full app: markup, Tailwind config, and JS logic
└── README.md
```

## How It Works

1. Paste or upload content into **List A** and **List B**.
2. Adjust comparison options (case sensitivity, whitespace handling, sorting, etc.) as needed.
3. Results update live in the **Comparison Dashboard** and the four **Comparison Results** panels:
   - `Only in List A`
   - `Only in List B`
   - `Shared (A ∩ B)`
   - `Union (A ∪ B)`
4. Copy, download, filter, or send items back into a list directly from each results panel.
5. Switch to **Visual Side-by-Side Diff** to see both lists highlighted line by line.

## Contributing

Issues and pull requests are welcome. If you spot a bug or have an idea for a new comparison option, feel free to open an issue.

## License

[MIT](./LICENSE)
