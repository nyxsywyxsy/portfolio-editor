# Personal archive — Portfolio Editor v1.0

A separate, browser-based editor designed for the existing **Portfolio v1.0 / schema 1** website. No dependencies, account sign-in, GitHub token, database, backend, or publishing API. The public portfolio does not need any code changes.

## Install on GitHub Pages

1. Open your separate `Portfolio-Editor` repository. Do not upload this editor to `portfolio` or `Bubble-Pop`.
2. Upload the included **index.html directly**, at the root of the repository. This single file contains the editor HTML, styling, JavaScript, instructions and a frozen copy of the public V1.0 renderer for previews. Do not copy only a portion of it. The README is optional.
3. Commit the file. In Settings → Pages, choose Deploy from a branch → main → / (root) → Save.
4. Use the actual Pages URL displayed in Settings. Expected URL for a repository named `Portfolio-Editor`: `https://nyxsywyxsy.github.io/Portfolio-Editor/`. If the repository name is lowercase, the URL path will also use that spelling.
5. Open in your normal browser, not a shared browser or incognito if you want local drafts to persist. Hard refresh if an older page is cached.

You may also open index.html from your computer, although browser storage and clipboard support on file URLs vary by browser. HTTPS GitHub Pages is recommended.

## Start with the current live files

The editor contains the original V1.0 sample project and journal entry, not a live copy of subsequent changes to your portfolio. In **Import & backups**, confirm your real public base URL (default `https://nyxsywyxsy.github.io/portfolio/`) and choose **Import all four live files**. This reads public settings.js, projects.js, journal.js and style.css. It does not write to GitHub or send the local editor data. The importer requires same-origin access or CORS. If it fails, download the four files from your public repo and import them with the file picker, or paste each complete file into the importer. Back up local edits before importing.

## Edit the existing Bubble Pop project

1. Projects → Bubble Pop → Edit. Keep its `bubble-pop` ID so the project URL stays the same.
2. Edit the title, format, description, tags, categories and media. Replace placeholder wording with your own writing. The course rubric expects your own text and real media.
3. Open the content blocks. The sample includes Overview, Development and Technical, with a video placeholder, image gallery, two-column layout, and GitHub link. Use the arrows to reorder blocks; add or duplicate blocks as needed. Add a diagram as an image. Paste the normal YouTube or Vimeo URL into a video block. The renderer creates the embed.
4. Preview this entry and use Phone to check its layout. Clear the sample label once it is complete; leave Include in public export enabled. Unpublished drafts are excluded from generated public files.
5. **Copy all projects.js** (not Copy entry code) to replace the existing project. On the public `portfolio` repository, open projects.js, edit it, select all old code, paste the entire replacement, review and commit. There is no need to edit index.html or script.js. Upload new image files at their exact paths.

## Add a new project or journal entry

1. Projects → New project, or Journal → New journal entry. New entries start as local drafts.
2. Fill in details. Enter a unique lower-case ID (e.g. `grounded`) and click Apply ID. Choose multiple categories, and type comma-separated tags. Select images or enter relative paths.
3. Add the content blocks, preview, and enable Include in public export when ready.
4. For a NEW entry only, choose Copy entry code. The generated object includes its trailing comma. Paste it below `// >>> PASTE NEW PROJECTS BELOW THIS LINE <<<` in projects.js, or below the corresponding journal marker in journal.js. Do not replace the surrounding array. For editing, removing, renaming or reordering existing entries, use Copy all projects.js or Copy all journal.js instead.
5. Commit in GitHub. The gallery, sidebar, category filters, tags, search and shareable entry links are handled automatically by the existing renderer. Journal dates control journal display order; featured projects sort before other projects.

## Images and videos

For a raster image selected from your computer (JPEG, PNG, WebP, GIF), the editor proposes `assets/<entry-id>/<filename>`, shows a local preview, and exports a file path, not embedded image data. In Media, download the selected image using its generated filename or use your original file with the exact generated name. Upload it to the indicated folder in the public portfolio. Check capitalization. To use an existing image or SVG diagram, type its existing asset path. The editor does not upload images automatically. Prefer optimized images; large selections can exceed browser storage capacity. For a video use a supported YouTube/Vimeo URL; the portfolio creates a click-to-load embed. You must host the video and check that embedding is allowed.

## Other sections

- **Categories & tags:** create, rename, reorder and remove categories. Rename updates matching project category assignments. Tag renames update projects and journal entries. After a category or tag change, export all affected files, not just one.
- **Appearance:** color pickers and HEX fields cover all 31 original named CSS colors (including alpha values for shadows). Copy the full stylesheet (recommended) or only the marked theme block. The complete stylesheet export retains imported CSS outside the theme block. Advanced fonts are manually editable in the labelled section of style.css. Preview uses the original trusted V1.0 CSS and engine, so unrelated custom layout or font edits to the live site are not reflected in the editor preview.
- **Website text:** edit identity, headings, subtitles, descriptions, navigation/empty-state/status labels, footer, About blocks, contact links and display toggles. Preserve placeholder tokens in status labels, such as `{shown}`, `{total}` and `{title}`. Copy the complete settings.js file.
- **Copy / export:** code output, full files, validation, media upload checklist and backup. If your browser disallows clipboard access, select the generated text box and manually copy the entire code. The download button also provides the complete file. Keep your public content current before overwriting it.
- **Import & backups:** save a backup JSON including drafts, settings, theme, imported stylesheet and local image data. Restore it on another computer to continue editing. Do not upload the backup to either public repository. Browser local storage is best-effort and limited; export backups frequently.

## Security and privacy

The editor is a public webpage if deployed on GitHub Pages. It is not a password-protected admin system. Visitors have no write access to your portfolio through the editor; the only publishing step is your own manual GitHub commit. The editor never uses credentials. Other visitors can use its sample editing tools in their own browser. Do not enter sensitive information on a shared device. Browser-origin storage is not a secure vault. Do not publish unpublished work or private files to a public repository, even if you hide an entry from the gallery. Starter media is copied from the already-published portfolio sample; replace it with your own approved final media in the public portfolio. Previews can request public image URLs and load external video hosts if you choose to load a video.

## Verification and limitations

Tested in Chromium with the actual Portfolio v1.0 files: importing all four files, sample and local draft previews, desktop/mobile layout, multiple category selection, category rename, single-entry and full-file exports, journal and text exports, theme replacement, draft exclusion, local image selection and path generation, supported YouTube URL conversion, and pasting generated code into the actual public renderer. JavaScript syntax and these browser interactions passed. Storage serialization was tested with a local test shim because the preview browser blocks normal origin navigation; verify persistent drafts and clipboard, public-file fetching, downloads and video playback on your actual HTTPS site. No live repository was changed or deployed. Full validation does not confirm that uploaded media files exist or that a video can be played on an external host.
