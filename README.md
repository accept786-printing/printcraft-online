# PrintCraft Online — Render Ready

## Easiest deployment
1. Upload this repository to GitHub.
2. In Render choose **New > Blueprint** and select the GitHub repository.
3. Render reads `render.yaml` and creates the free web service plus free PostgreSQL database.
4. When prompted for `ADMIN_PASSWORD`, enter a strong password.
5. Open the generated `onrender.com` URL. Admin is at `/admin`.

## Manual Web Service
If you use **New Web Service** instead of Blueprint, choose Docker, then add:
- `ADMIN_USERNAME=admin`
- `ADMIN_PASSWORD=<your strong password>`
- `SECRET_KEY=<generate a long random secret>`
- `DATABASE_URL=<the Render Postgres connection string>`
Set Health Check Path to `/health`.

The container listens on Render's `PORT` variable (default 10000).

## Important free-tier note
Render says Free web services have ephemeral local filesystems, so uploaded files stored only under `/static/uploads` can disappear after restarts/redeploys. Free Render Postgres persists relational data but expires after 30 days. For a serious production site, move uploads to object storage and upgrade hosting/database.
