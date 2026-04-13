# Markdown Notes Application

Production-ready full-stack Markdown Notes app built with React, Express, and SQLite.

## Tech Stack

- Frontend: React (hooks), Axios, React Markdown
- Backend: Node.js, Express.js
- Database: SQLite

## Folder Structure

```text
Markdown_notes_Application/
  backend/
    controllers/
      notesController.js
    models/
      db.js
    routes/
      notesRoutes.js
    server.js
    package.json
    .env.example
  frontend/
    public/
      index.html
    src/
      components/
        NotesList.js
        Editor.js
        Preview.js
      pages/
        Home.js
      services/
        api.js
      App.js
      index.js
      styles.css
    package.json
    .env.example
  .gitignore
  README.md
```

## Features

- Notes CRUD (create, list, update, delete)
- Markdown editor with live split-screen preview
- Debounced auto-save (650ms) + manual save button
- SQLite persistence
- Search notes
- Active note highlighting
- Responsive UI

## API Endpoints

Base URL: `http://localhost:5000/api`

- `GET /notes` - Fetch all notes
- `POST /notes` - Create a note
- `PUT /notes/:id` - Update a note
- `DELETE /notes/:id` - Delete a note
- `GET /health` - Health check

Response format:

```json
{
  "success": true,
  "data": {},
  "message": ""
}
```

## Environment Variables

### Backend (`backend/.env`)

```env
PORT=5000
DB_FILE=./notes.db
```

### Frontend (`frontend/.env`)

```env
REACT_APP_API_URL=http://localhost:5000/api
```

## Setup and Run

### 1. Install dependencies

```bash
cd backend
npm install

cd ../frontend
npm install
```

### 2. Configure env files

```bash
# From project root
copy backend\.env.example backend\.env
copy frontend\.env.example frontend\.env
```

Use `cp` instead of `copy` on macOS/Linux.

### 3. Run backend

```bash
cd backend
npm run dev
```

Backend runs on `http://localhost:5000`.

### 4. Run frontend (new terminal)

```bash
cd frontend
npm start
```

Frontend runs on `http://localhost:3000`.

## Notes on Architecture

- Clear separation of concerns across routes, controllers, and db model.
- Frontend logic lives in `Home.js`; UI remains componentized and reusable.
- API integration is centralized in `src/services/api.js`.
- Auto-save uses a debounce timer to reduce unnecessary API calls.

## Future Enhancements

- Dark mode toggle
- JWT authentication
- Markdown version history
- Tagging and filtering support
