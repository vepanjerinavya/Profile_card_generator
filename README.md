# User Profile Card Generator

A responsive form-based web application that collects user details, processes them on a Node.js/Express server, renders a dynamic profile card, and stores profile records in SQLite.

## Features

- Profile form: name, bio, comma-separated skills and social links.
- Live browser preview while typing.
- Server-side validation and string cleaning.
- Safe DOM rendering with `textContent` (user input is not inserted as HTML).
- SQLite database storage.
- API endpoints to create, list and retrieve profiles.
- Responsive layout for mobile and desktop.

## Requirements

- Node.js 18 or later
- npm

## Run locally

1. Download or clone this repository.
2. Open the project folder in VS Code or a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the server:

   ```bash
   npm start
   ```

5. Open **http://localhost:3000** in your browser.

The SQLite database is created automatically at `data/profiles.db` the first time the server starts.

## API

### Create a profile

`POST /api/profiles`

JSON body:

```json
{
  "name": "Alex Morgan",
  "bio": "Computer science student who enjoys building web apps.",
  "skills": "HTML, CSS, JavaScript",
  "github": "https://github.com/alex",
  "linkedin": "https://linkedin.com/in/alex",
  "website": "https://example.com"
}
```

Returns `201` with the saved profile, or `400` with validation errors.

### List profiles

`GET /api/profiles`

### Get one profile

`GET /api/profiles/:id`

## Deploy

Deploy to a Node.js host such as Render or Railway:

1. Push this project to GitHub.
2. Create a new Web Service from the repository.
3. Build command: `npm install`
4. Start command: `npm start`
5. If the hosting provider uses an ephemeral filesystem, attach a persistent disk and configure the database path before using this app for long-term production data.

For Render, add a persistent disk mounted at `/opt/render/project/src/data` so the SQLite database survives redeploys. Keep the `data/` directory out of Git.

## Project structure

```text
user-profile-card-generator/
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── data/                 # created automatically; ignored by Git
├── server.js
├── package.json
├── .gitignore
└── README.md
```

## Notes

- Social links are optional; when supplied, they must use HTTP or HTTPS.
- Skills are comma-separated. The server stores up to 10 unique skills.
- The app limits the name to 50 characters and bio to 240 characters.
