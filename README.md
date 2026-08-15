# PrintCraft Online Production Version

This is the production-ready starting point for moving the website from browser storage to a real server/database.

## Run locally
1. Install Docker Desktop.
2. Copy `.env.example` to `.env` and change all secrets.
3. Run `docker compose up --build`.
4. Open `http://localhost:8000`.
5. Admin: `http://localhost:8000/admin`.

## Production
Deploy the Docker container and PostgreSQL database on a VPS/cloud provider, attach your domain, enable HTTPS, and keep the database/uploads on persistent storage.

## What is now server-side
Business settings, products, services, pricing, gallery, orders, social links, SEO and uploaded images are stored in PostgreSQL/server storage instead of localStorage.

## Security
Change all demo secrets before deployment. Use HTTPS. Do not expose PostgreSQL directly to the internet. Set a strong SECRET_KEY and ADMIN_PASSWORD.
