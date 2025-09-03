# Media Metadata Editor

So one day, I needed a quick and easy way to edit metadata in PNG and MP4 files. Instead of trying multiple and sometimes outdated tools with a little clunky interfaces, here is exactly what I wanted: a clean, fast, and standalone tool that just works.

No installations. No servers. No hassle.

A standalone, lightweight, offline HTML tool to view view, edit, and save metadata in media files with an adequate UI,  directly in browser.

## AI Assistance Note

Model used: Qwen3-235B-A22B-Instruct-2507 

While the concept and UX flow are one part, an AI lending hand to help refine and implement parts of the JavaScript logic — especially around binary file parsing and PNG/MP4 metadata handling, it is really helpful as JS and HTML aren't my primary areas of expertise.

🔧 **Edit text chunks in PNGs** | 🎬 **Edit tags in videos** | 💾 **Download updated files**

---

## Features

- **No server or internet needed** – runs 100% in-browser
- **Drag & drop** or click to upload files
- **PNG Support**:
  - View and edit multiple `tEXt` chunks by key/name
  - Preserves all existing metadata
  - Select which chunk to edit using a dropdown
- **MP4/MKV Support**:
  - Reads common metadata: title, artist, album, comment, genre, year
  - Basic editing support (limited by browser capabilities)
- **Dark Mode** toggle for comfortable viewing
- **Edits are non-destructive** – original file stays safe
- **Download** edited file with `_edited` suffix

---

## PNG Text Chunks

PNG files can store multiple text-based metadata chunks (called `tEXt`). Each has:
- A **keyword/key** (e.g., `Software`, `Description`, `Author`, or custom names)
- A **value** (arbitrary text)

This tool lets you:
- See all text chunks
- Select which one to edit
- Modify content and save a new version

> Useful for AI-generated images, embedding prompts, or cleaning metadata. Which was the main goal of this whole thing.

---

## MP4/MKV Metadata

Supports reading and editing of common metadata fields stored in video files:
- Title (`©nam`)
- Artist (`©ART`)
- Album (`©alb`)
- Comment (`©cmt`)
- Genre (`©gen`)
- Year (`©day`)

ComfyUI writes prompt metadata in comment section. 

> ⚠️ Note: Due to browser limitations, MP4 writing is simplified and may not work in all players.

---

## How to Use

1. **Open** [`media-metadata-editor.html`](media-metadata-editor.html) in any modern browser (Chrome, Firefox, Edge)
2. **Drag & drop** a `.png`, `.mp4`, or `.mkv` file into the dashed area
3. For PNGs:
   - Use the **"Select Chunk"** dropdown to choose which metadata key to edit
   - Modify the text in the editor
4. For MP4s:
   - Edit the JSON directly (supports `title`, `artist`, `comment`, etc.)
5. Click **"Download Edited File"** to save your changes

The output file will be named: `[original_name]_edited.[ext]`

---

## Privacy & Security

- **No data leaves your device**
- Files are processed entirely in memory
- Nothing is uploaded or stored
- Works completely offline

Perfect for sensitive or private media.

---

## Development

This is a single-file HTML app with no dependencies. To extend:

```bash
# Just open the file
open media-metadata-editor.html
```

All logic is in plain JavaScript using Web APIs:
- `FileReader` for file access
- `DataView` for binary parsing
- `Blob` + `URL.createObjectURL` for download

---

## License

MIT – Free to use, modify, and share.

# Who am I?

A ghost...