# Agents Hub

An interactive demo of a shared workspace for people, AI agents, and CI. Browse activity, tasks, project documents, decisions, and agent handoffs using sample data.

## Run locally

Open `hub/index.html` in a browser, or run `python3 -m http.server 8000` from the repository root and visit <http://localhost:8000/hub/>.

The demo runs entirely in the browser. Changes to sample tasks reset on reload. It requires no account, database, or API credentials.

## Deploy

Use the repository root as the static site root. On Vercel, choose **Other** as the framework preset. The demo entry point is `/hub/`.
