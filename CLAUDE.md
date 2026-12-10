# celeste-rl-web
Results writeup site for ../celeste-rl. React + Vite + TS, deployed to GitHub Pages under base `/celeste-rl-web/`.
- Dev: `npm run dev -- --host` -> http://100.91.200.79:5173/celeste-rl-web/
- Deploy: `npm run deploy` (builds, then gh-pages -d dist). Lint: `npm run lint`.

Phone testing: user often works over SSH from an iPhone. Bind dev servers to 0.0.0.0, run them in a detached tmux window, and give the URL `http://100.91.200.79:<port>`. Index of all projects: ~/projects/Dev (vault).
