# UID project

A small Podcast Manager frontend + server demo built with Vite and Express (server/).

## Quick start

Requirements: Node.js 16+ and npm

1. Install dependencies

```powershell
cd "D:\UID 1\UID project"
npm install
cd server
npm install
cd ..
```

2. Run the dev server (frontend)

```powershell
# from project root
npm run dev
```

3. Run the backend

```powershell
# from server folder
node index.js
# or, if using nodemon:
# npx nodemon server/index.js
```

## What changed

- The frontend styles in `src/styles/index.css` were updated to a darker, colorful theme with gradients, stronger contrasts, hover and focus states, and utility classes for accent text and badges.

## Notes

- Folder names contain spaces (e.g., `D:\UID 1\UID project`). Use quotes when changing directories in PowerShell: `Set-Location 'UID project'`.
- To initialize a git repository inside this project folder, run:

```powershell
Set-Location 'UID project'
git init
git add .
git commit -m "chore: initial commit"
```

## Next steps

- Run the dev server and open the app in your browser to visually validate the new theme.
- Optionally add a light/dark theme switcher and improve specific page layouts.
