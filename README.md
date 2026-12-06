# Devarsh Soni – Docker 3-Tier Architecture Tutorial & Blog App

A containerized **3-Tier Blog Application** built with **Nginx**, **Node.js (Express)**, and **MongoDB**, complete with a static **GitHub Pages** tutorial site in `docs/`.

## Architecture

| Tier | Service | Technology | Port |
| --- | --- | --- | --- |
| **Presentation** | `frontend` | Nginx Alpine + HTML/CSS/JS | `3000:80` |
| **Application** | `backend` | Node.js 18 + Express + Mongoose | `5000:5000` |
| **Data** | `db` | MongoDB + `mongo-data` volume | `27017:27017` |

## Run Locally with Docker Compose

```bash
docker compose up --build -d
```

- **Frontend Blog UI**: http://localhost:3000
- **Backend API**: http://localhost:5000/posts

To stop containers:

```bash
docker compose down
```

## Deploy Tutorial Site on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, set **Source** to **GitHub Actions** (or **Deploy from a branch** → `main` → `/docs`).
4. Your site will be live at `https://<your-github-username>.github.io/<repo-name>/` (or `https://<your-github-username>.github.io/` if the repo is named `<your-github-username>.github.io`).

## Author

- **Devarsh Soni** — [devarshsonibrn@gmail.com](mailto:devarshsonibrn@gmail.com)
