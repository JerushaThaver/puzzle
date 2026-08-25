# Puzzle Studio

A browser-based image-to-jigsaw puzzle built with Angular, Canvas and Node.js/Express.

## Features
- Drag-and-drop or file-picker image upload
- 100, 250, 500, 1,000 and 2,500 piece presets
- Procedurally generated jigsaw tabs and blanks
- Canvas-based rendering so large puzzles do not create thousands of DOM elements
- Drag pieces and snap them into their home position
- Shuffle, reset, progress percentage and timer
- Responsive UI
- Node/Express image upload API ready for persistent storage or accounts later

## Run

Requirements: Node.js 20+

```bash
npm install
npm run install:all
npm run dev
```

Then open `http://localhost:4200`.

The Angular dev server proxies `/api` to the Express server on port 3000.

## Architecture

- `client/`: Angular standalone application + Canvas puzzle engine
- `server/`: Express API + Multer upload endpoint
- Puzzle generation is intentionally client-side so a user's image does not have to be uploaded just to play. The API is included for a future gallery, accounts, saved puzzles, or cloud storage.

## Production direction

For a production version, add authentication, object storage (S3/Supabase Storage), a database for puzzle metadata, Web Workers for expensive puzzle preparation, and persistent piece positions for resumable games.
