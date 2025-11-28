# Student Attendance Demo

This is a small single-file demo that implements an attendance management UI using React's `useReducer` hook.

Features:

- List of students with buttons to mark them Present or Absent.
- Reducer actions: `MARK_PRESENT`, `MARK_ABSENT`, `RESET`.
- Final attendance displayed in a table and a quick summary counts.

How to run:

1. Open `index.html` in your web browser (no build step required). For example, double-click the file or use a local file server.

Notes:

- This demo uses React via CDN and Babel in the browser for quick iteration. For production, use a bundler (Vite, Create React App, etc.) and move the component into proper source files.
- To adapt this to an API-driven app, replace the `STUDENTS` constant with fetch logic and possibly persist attendance updates to a server.

TODO / Next steps:

- Add per-class and per-date selection (store attendance by date).
- Add confirmation before resetting.
- Add persistent storage (localStorage or server API).
