# Docxer Plus for Obsidian

Docxer Plus is a fork of [Docxer](https://github.com/Developer-Mike/obsidian-docxer) that keeps the original DOCX preview and conversion workflow and adds basic RTF support.

## Supported Files

- `.docx`
- `.rtf`
- `.rtf.doc`
- `.doc` files that are actually RTF content

Old binary Microsoft Word `.doc` files are not converted. When a `.doc` file does not start with RTF data, Docxer Plus shows a warning instead of trying to parse it.

## Usage

1. Add a supported document file to your vault.
2. Open the file in Obsidian.
3. Click `Convert` in the top right corner of the preview to create a Markdown file.

For files named like `NLC Tasks.rtf.doc`, conversion creates `NLC Tasks.md`.

## Local Installation

1. Run `npm install`.
2. Run `npm run build`.
3. Create this folder in your vault:

```text
<vault>/.obsidian/plugins/obsidian-docxer-plus/
```

4. Copy these files from `dist/` into that folder:

```text
main.js
styles.css
manifest.json
```

5. Enable `Docxer Plus` in Obsidian community plugins.

## Implementation

DOCX support is inherited from Docxer:

- `docx-preview` renders DOCX previews.
- `mammoth` converts DOCX to HTML.
- Obsidian/Turndown converts HTML to Markdown.

RTF support uses a local parser in `src/utils/rtf-utils.ts`. It focuses on readable text conversion for common RTF files and handles line breaks, tabs, encoded characters, bullets, and RTF-backed `.doc` files.

## Attribution

This fork is based on Docxer by Developer-Mike and remains under the upstream GPL-3.0 license.
