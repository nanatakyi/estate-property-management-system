# Estate Property Management System

A full-stack starter for an estate developer/property management business.

## Technology
- Frontend: React + Vite
- Backend: Django + Django REST Framework
- Database: PostgreSQL
- Authentication: JWT (SimpleJWT)
- Containers: Docker Compose
- Web server: Nginx (production configuration included)

## Current starter features
- Public homepage and property catalogue
- Property detail view
- Enquiry submission form
- Admin dashboard shell
- Django admin for managing properties, projects and enquiries
- REST API for published properties, projects and enquiries
- PostgreSQL via Docker Compose
- Environment variable template and basic production Nginx configuration

This is a development foundation, not a production-certified system. Before going live, complete the security, testing, backups, monitoring, privacy and deployment checklist below.

## Requirements
- Docker Desktop (Windows/macOS) or Docker Engine + Docker Compose (Linux)
- Git
- VS Code (recommended)

## Quick start (Git Bash)
1. Extract this folder.
2. Open Git Bash in `estate-property-management-system`.
3. Copy the environment template:

   ```bash
   cp .env.example .env
   ```

4. Build and start the services:

   ```bash
   docker compose up --build
   ```

5. Open:
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:8000/api/
   - Django admin: http://localhost:8000/admin/

6. In a second Git Bash terminal, create a Django administrator:

   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

   Follow the prompts, then sign in at `/admin/`.

## Useful commands
```bash
# See running containers
docker compose ps

# View logs
docker compose logs -f

# Stop containers (keeps database volume)
docker compose down

# Run database migrations
docker compose exec backend python manage.py migrate

# Create migrations after changing models
docker compose exec backend python manage.py makemigrations

# Create an administrator
docker compose exec backend python manage.py createsuperuser
```

`docker compose down -v` deletes named volumes, including the local PostgreSQL database. Do not run it unless you intentionally want to erase that data.

## Initial API endpoints
- `GET /api/health/`
- `GET /api/properties/`
- `GET /api/properties/<id>/`
- `GET /api/projects/`
- `POST /api/enquiries/`
- `POST /api/auth/token/`
- `POST /api/auth/token/refresh/`

The public API only returns published properties and projects. Use Django admin to add records and mark them as published.

## GitHub setup
Create an empty GitHub repository, then run:

```bash
git init
git add .
git commit -m "Initial estate property management project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own repository URL. Never commit `.env` or production secrets.

## Development roadmap
1. Confirm company identity, branding and business rules.
2. Complete property CRUD in a dedicated dashboard (currently Django admin is provided).
3. Add staff roles and granular permissions.
4. Add image uploads using secure media storage.
5. Add search filters, pagination and map locations.
6. Add inspection scheduling and enquiry workflow.
7. Add reports, audit logs and customer portal if required.
8. Add automated tests and CI with GitHub Actions.
9. Configure production static/media storage, HTTPS, backups and monitoring.
10. Perform security review before public launch.

## Important production checklist
- Change `DJANGO_SECRET_KEY` and database credentials.
- Set `DJANGO_DEBUG=False` and configure `DJANGO_ALLOWED_HOSTS`.
- Configure HTTPS and secure cookies.
- Use a managed/object storage service for property images.
- Add spam protection and rate limiting to public forms.
- Add privacy notice, consent/retention rules and access controls.
- Set up encrypted backups and test restoration.
- Run dependency/security scans and automated tests.
- Do not expose Django admin to the public without appropriate protection.
