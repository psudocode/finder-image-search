# Finder Image Search

![Finder Image Search icon](./assets/fis-icon.png)

A [Raycast](https://www.raycast.com) extension for finding images on your Mac by filename. Search your folders, preview results in a thumbnail grid, then open, copy or drag them into your design tools.

## Features

- **Filename search:** Find images across several folders at once, including all subfolders.
- **Thumbnail grid:** Browse results as large previews, with Quick Look, file size and modified date.
- **Drag and drop:** Drag a result straight into an editor, a browser upload or a chat.
- **Quick actions:** Open, show in Finder, copy the path, or copy the file itself.
- **Open With:** Send an image to Photoshop, Figma, Sketch, GIMP or Pixelmator Pro.
- **Folder management:** Add and remove search folders with the native file picker. Changes apply right away.
- **Sensible defaults:** With no folders configured, it searches `~/Pictures`, `~/Desktop` and `~/Downloads` (the ones that exist).

## Commands

| Command              | What it does                                                          |
| -------------------- | --------------------------------------------------------------------- |
| **Search Image**     | Search by filename and browse, preview, open or copy the results.     |
| **Manage Directory** | Choose which folders are searched, with shortcuts for common folders. |

## Supported formats

JPG, JPEG, PNG, GIF, BMP, WebP, TIFF, SVG, ICO, HEIC

## Install (from source)

**Requirements:** macOS, Raycast, Node.js 18+ and npm.

```bash
git clone https://github.com/psudocode/finder-image-search.git
cd finder-image-search
npm install
npm run dev     # loads the extension into Raycast in development mode
```

Once `npm run dev` has run, the extension stays available in Raycast. Stop the dev server whenever you like.

### Scripts

| Command            | What it does                                 |
| ------------------ | -------------------------------------------- |
| `npm run dev`      | Run the extension in Raycast with hot reload |
| `npm run build`    | Build the extension (`ray build`)            |
| `npm run lint`     | Lint with Raycast's ESLint config            |
| `npm run fix-lint` | Auto-fix lint issues                         |

## Tech stack

TypeScript · React · [Raycast API](https://developers.raycast.com) (`@raycast/api`, `@raycast/utils`)

## Project structure

```
src/
  search-image.tsx      # Search Image command (grid, actions, drag and drop)
  manage-directory.tsx  # Manage Directory command
assets/
  fis-icon.png          # Extension icon
```

## License

MIT, as declared in `package.json`.

---

Create with ❤️ Love
