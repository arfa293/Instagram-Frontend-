# Instagram Social App — Frontend

A React single-page application for a social networking project. It connects to a separate Django REST Framework backend.

## Tech stack

- React 18
- React Router
- Redux Toolkit and React Redux
- Axios
- Bootstrap

## Features implemented in the current source

- User registration and email/password login
- Authenticated home feed
- Create posts and view posts from followed users
- User profile and public profile pages
- Follow/unfollow users; view followers and following
- Update profile bio, username, and profile picture
- Like and comment UI flows

## Run locally

Use the repository root (the folder containing the top-level `package.json`):

```bash
npm install
npm start
```

The React development server normally opens at `http://localhost:3000`.

Create a production build with:

```bash
npm run build
```

Run the existing test runner with:

```bash
npm test -- --watchAll=false
```

## Backend connection

Start the Django backend separately and make sure it is available at `http://127.0.0.1:8000` or `http://localhost:8000`. The current frontend source contains local backend URLs in its API calls; update those URLs before deploying the frontend to another environment.

The backend project is maintained in the companion repository: [Instagram Backend](https://github.com/arfa293/Instagram).

## Repository layout

The React app's root-level `package.json`, `package-lock.json`, `public/`, and `src/` directory are the single application entry point. The duplicate nested `insta_frontend/` copy was removed from the portfolio-cleanup branch.

## Testing status

The repository contains the default Create React App test scaffold. Feature-specific component, Redux, and API integration tests should be added; a successful production build has not yet been verified as part of this repository cleanup.
