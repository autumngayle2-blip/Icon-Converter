# Icon Converter

This repository is the **single source project** for Icon Converter. The master application file is `Icon Converter.html`. `index.html` is only a redirect for static web hosting.

## Included
- Existing designs and PNG/ICO import/export controls
- Individual color editing, hex values and color swatches
- Saved color combinations and image grouping review
- IndexedDB library storage and JSON backup/restore
- Save Grouping Decisions workflow

## Use locally
Open `Icon Converter.html` in a browser. Keep backups of your library. Browser storage is tied to the browser and site origin; switching from a local file to a hosted site may not carry over the library. Use **Export library backup** in the old editor and **Restore library backup** in the new one.

## Publish to GitHub Pages (optional)
1. Create a GitHub repository and upload this project or push this Git history.
2. In repository Settings > Pages, select **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Once published, the site opens through `index.html` and redirects to the master HTML file.

**Privacy:** GitHub Pages websites can be public. Do not commit personal saved libraries or private images to the repository. Images imported within the app are stored in your browser, not automatically uploaded to the repository.

## Updating safely
1. Propose changes and obtain explicit approval before editing.
2. Make a Git commit before and after a change, with a clear description.
3. Keep the master filename `Icon Converter.html`; preserve unrelated features and saved data formats.
4. Validate JavaScript syntax and test in a browser before publishing.
5. Export the library backup before changing storage code.

## Current limitations
This is a version-controlled **local project**, not yet connected to an online GitHub account or deployed. No automated browser integration tests are included, so behavior in the user's browser is not certified.
