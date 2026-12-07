# Literature Screener

A single-file, in-browser tool for screening literature candidates. Load your search results, decide **include / maybe / exclude** for each item with an optional note, and export the decisions or the included items as BibTeX.

No installation, no server, no account: open `index.html` in a browser (or use the GitHub Pages link of this repository). Files are read locally and never uploaded.

## Features

- Import from **JSON** (this tool's format), **BibTeX** (Zotero, JabRef, Google Scholar), **RIS** and **CSV/TSV** (IEEE Xplore, Scopus, Web of Science, or any table with a `Title` column).
- Several files can be loaded into one project. Duplicates are merged by DOI or by title.
- Cards show authors, year, venue, summary, abstract, keywords, a relevance score with a reason, and links.
- Filter by text, decision and recommendation. Sort by section, relevance, year or title.
- Keyboard: focus a card and press `1` include, `2` maybe, `3` exclude, `0` clear.
- Several projects per browser, stored in local storage.
- Export: the whole project (JSON), decisions only (JSON), included items (BibTeX), included + maybe (BibTeX), all candidates with decisions (CSV).

## Quick start

1. Open `index.html` and press **Load example** to try it on 30 fictional candidates, or start a **New project**. The example is a separate project: loading it again resets it to its initial state, and your own projects are not touched.
2. Export your search results from the database or reference manager (BibTeX, RIS or CSV) and drop the files on the page.
3. Screen the cards. Decisions are saved in the browser as you go.
4. Use **Export… → Project with decisions (JSON)** as a backup, or to continue on another computer. Browser storage is tied to the browser and, for local files, to the file path.

## Input formats

### JSON (recommended when you prepare candidates yourself)

See [`examples/example-candidates.json`](examples/example-candidates.json) (the same 30 fictional candidates as the **Load example** button; the DOIs use the `10.5555` test prefix and do not resolve).

```json
{
  "format": "literature-screener/1",
  "project": { "title": "…", "description": "…", "relevanceScale": "…" },
  "sections": [ { "id": "core", "title": "1. Core topic", "description": "optional" } ],
  "candidates": [
    {
      "section": "core",
      "title": "Required",
      "authors": ["First Last"],
      "year": 2025,
      "venue": "Journal or conference",
      "doi": "10.xxxx/…",
      "url": "https://…",
      "pdf": "https://…",
      "links": [ { "label": "Publisher page", "url": "https://…" } ],
      "abstract": "…",
      "summary": "Your own short summary",
      "keywords": ["…"],
      "relevance": 8,
      "relevanceNote": "Why it matters",
      "recommendation": "core | consider | exclude",
      "type": "article | inproceedings | book | misc",
      "meta": "Free text shown under the title"
    }
  ],
  "decisions": { "<candidate id>": { "decision": "include | maybe | exclude", "note": "…" } }
}
```

Only `title` is required. A plain array of candidates also works. Each candidate gets an id: the given `id`, else `doi:<doi>`, else one derived from the title.

### BibTeX, RIS

Title, authors, year, venue, DOI, URL, abstract and keywords are read. Each file becomes a section named after the file.

### CSV / TSV

The delimiter (comma, semicolon, tab) is detected. Recognised columns, case-insensitive:

| Field | Column names |
|---|---|
| title | Title, Document Title, Article Title, TI |
| authors | Authors, Author, Author full names, AU, AF (separated by `;`) |
| year | Year, Publication Year, PY, Date |
| venue | Source title, Publication Title, Journal, SO, Venue |
| doi | DOI, DI |
| url | Link, PDF Link, URL |
| abstract | Abstract, AB |
| keywords | Author Keywords, Keywords, DE, Index Keywords, IEEE Terms |
| own fields | section, summary, relevance, relevance note, recommendation, decision, note, id |

The CSV export of this tool can be loaded back with its decisions.

## Preparing candidates with a language model (optional)

If you use a language model to pre-screen search results, ask it to return this tool's JSON format, and keep the decision for yourself. Example prompt:

> Here are my search results (BibTeX/CSV below) and my research question: "…". For each item return a JSON object in the Literature Screener format: keep title, authors, year, venue and DOI exactly as given; write a 2-3 sentence `summary` from the abstract only; give `relevance` from 1 to 10 using this scale: "…"; explain the score in one sentence in `relevanceNote`; set `recommendation` to core, consider or exclude; group the items into `sections` by topic. Do not invent DOIs, venues or results. Return only the JSON.

Treat model scores as a sorting aid, not as evidence, and check each item yourself.

## Privacy

Everything runs locally in the browser. Nothing is sent anywhere. Links on the cards open the publisher pages only when you click them.

## License

[MIT](LICENSE)
