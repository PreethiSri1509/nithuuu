# Birthday Surprise for Nithila

A single-page, mobile-first digital scrapbook that runs directly in a browser and is ready for GitHub Pages. It uses only HTML, CSS, and vanilla JavaScript—no build step or packages.

## Structure

```text
Birthday-Surprise/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/       # Put your photos here
│   ├── audio/        # Optional local audio files
│   ├── icons/
│   ├── fonts/
│   ├── stickers/
│   ├── effects/
│   └── placeholders/
└── README.md
```

## Customizing the surprise

All editable text content is at the top of `script.js` in `CONFIG`.

- **Photos:** Put image files in `assets/images/`. Replace the gradient placeholder elements in `index.html` or update the memory cards created by `renderMemories()` in `script.js` to use `<img src="assets/images/your-photo.jpg" alt="Description">`.
- **Song:** Set `songUrl` to the shareable Google Drive link. The player intentionally does not autoplay; it offers an “Open song” link and a decorative record animation.
- **Wedding date:** Update `weddingDate` in `script.js` using a date such as `2027-12-31T18:00:00`.
- **Memories and wishes:** Update the `memories` and `wishes` lists in `script.js`.
- **Letters:** Replace the placeholder text in the `#letter` section and `.final-letter` in `index.html`.

## Local preview

Open `index.html` directly in a modern browser. No server is required.

## Deploy to GitHub Pages

1. Create a new GitHub repository and upload the contents of `Birthday-Surprise` (not the enclosing folder, unless you set Pages to that folder).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then choose `main` and `/ (root)`.
4. Save. GitHub will provide the public website URL in a minute or two.

Google Fonts are loaded from Google; everything else is self-contained. Add any custom media under `assets/` and keep paths relative so the site continues to work on GitHub Pages.
