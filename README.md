# Branch Library Lending Tracker

A single-page web app for tracking book loans across five library branches in Riga. Built as a course project for my IT bachelor's at Riga Nordic University.

## Features

- **Catalogue:** add titles with author, branch, genre and number of copies
- **Circulation:** check copies out and back in; availability updates live
- **Search and filters:** by title or author, by branch, by status (on shelf / all on loan)
- **Live stats:** titles tracked, copies on shelf, copies on loan, active branches
- **Librarian mode:** adding, checking out and deleting are locked until a librarian signs in; visitors get a read-only view
- **Persistence:** data is saved in the browser with `localStorage`, so it survives a page reload

## Tech

Plain HTML, CSS and JavaScript in one file (`index.html`). No frameworks, no build step.

## How to run

1. Download or clone the repo.
2. Open `index.html` in any modern browser.
3. Sign in with username `librarian` and choose any branch as the password.

## Known limitations

- The sign-in is a **front-end demo only**. Credentials are checked in the browser, so it isn't real security. A real version would check them on a server.
- Data lives in one browser's `localStorage`, so it isn't shared between devices or users.
- Titles are inserted with `innerHTML`, so they should be escaped before this is used with untrusted input.

## What I learned

DOM manipulation, form handling, array methods (`filter`, `reduce`, `find`), saving state with `localStorage`, and responsive CSS Grid layouts.
