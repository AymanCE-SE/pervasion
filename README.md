# Jumooh Media Portfolio

A modern platform application showcasing creative design works, deployed on Vercel.

## Production Deployment

- **Frontend**: [pervasion.vercel.app](https://pervasion.vercel.app/)
- **API root**: [pervasion-api.vercel.app/api](https://pervasion-api.vercel.app/api/)
- **Django admin**: [pervasion-api.vercel.app/admin](https://pervasion-api.vercel.app/admin/)

The frontend and backend are separate Vercel projects. Set this environment
variable in the frontend Vercel project, then redeploy the frontend:

```env
VITE_API_URL=https://pervasion-api.vercel.app/api
```


## Technology Stack
- React with Vite (client-side rendering)
- Redux Toolkit for state management
- i18next for Arabic/English localization
- Framer Motion for animations
- Bootstrap 5 for responsive layout

**Rendering:** Client-side rendering (CSR) powered by Vite — this project does not use SSR.

- **Backend**:
  - Django & Django REST Framework
  - PostgreSQL (recommended for production)
  - JWT Authentication (simplejwt)
  - Custom user model
  - Media file handling
  - Multilingual support

## Features
- Responsive design with dark/light theme
- Bilingual support (Arabic/English)
- Project portfolio with image galleries
- Contact form with email notifications
- Admin dashboard for content management
- Secure file upload and management
- Social media integration


## Prerequisites

- Node.js 16+ (for frontend)
- Python 3.8+ (for backend)
- PostgreSQL (for production)
- Git

## Quick Start

### 1. Clone the repository

```bash
git clone <repository-url>
cd Portfolio
```

### 2. Set up the Backend

```bash
# Navigate to backend
cd backend

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Unix/MacOS:
# source venv/bin/activate

# Run the setup script (Windows)
.\setup_fix.ps1
# On Unix/MacOS:
# bash setup.sh

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration
# For production, set DATABASE_URL for PostgreSQL

# Start the development server
venv\Scripts\python manage.py runserver
```

#### Database Configuration

The application supports both SQLite (development) and PostgreSQL (production):

- **Development**: SQLite is used by default when no DATABASE_URL is set
- **Production**: Set the DATABASE_URL in your .env file to use PostgreSQL

```
DATABASE_URL=postgres://username:password@hostname:port/database_name
```

### 3. Set up the Frontend

```bash
# Navigate to frontend
cd ../frontend

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your API URL

# Start the development server
npm run dev
```

## File Upload Functionality

The application now supports direct file uploads for project images:

- **Main Image**: Each project has one main image that is displayed in the project list and as the featured image
- **Additional Images**: Projects can have multiple additional images that are displayed in the project detail page

The admin dashboard provides an intuitive interface for uploading and managing images:

1. Navigate to the admin dashboard at `/admin/projects`
2. Create a new project or edit an existing one
3. Use the file upload fields to select images from your computer
4. For additional images, you can select multiple files at once
5. Preview images before saving
6. Remove unwanted images using the remove button

## Development

### Running the application

1. Start the backend server:
   ```bash
   cd backend
   python manage.py runserver
   ```

2. In a new terminal, start the frontend development server:
   ```bash
   cd frontend
   npm run dev
   ```

### Accessing the application

- Frontend: http://localhost:5173
- Backend API: http://localhost:8000/api
- Admin interface: http://localhost:8000/admin
- API Documentation:
  - Swagger UI: http://localhost:8000/api/docs/
  - ReDoc: http://localhost:8000/api/redoc/

## Environment Variables

### Backend (`.env` in `backend/`)

```env
# Django
DEBUG=True                # Set to False in production
SECRET_KEY=your-secret-key  # NEVER commit this to version control
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
# For development you can use SQLite, but set a proper DATABASE_URL for production
DATABASE_URL=sqlite:///db.sqlite3  # For development
# DATABASE_URL=postgres://user:password@localhost:5432/dbname  # For production

# CORS (use your Vercel frontend origin in production)
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

# Media files
MEDIA_URL=/media/
MEDIA_ROOT=media/
```

**Security notes:**
- Do **not** commit `SECRET_KEY`, `DATABASE_URL` with plaintext credentials, or other secrets.
- In production: `DEBUG=False`, a secure `SECRET_KEY`, explicit `ALLOWED_HOSTS`, and explicit `CORS_ALLOWED_ORIGINS` are required.

### Frontend (`.env` in `frontend/`)

```env
# Production API URL (set this in the frontend Vercel project)
VITE_API_URL=https://pervasion-api.vercel.app/api
# Local development when backend runs separately:
# VITE_API_URL=http://localhost:8000/api
VITE_APP_NAME=Portfolio
VITE_APP_DESCRIPTION=A modern portfolio application
VITE_DEFAULT_LANGUAGE=en
```

**Notes & Troubleshooting:**
- If you use Vite dev server with a proxy, make sure the backend `ALLOWED_HOSTS` includes your dev host (e.g., `localhost:5173`) or configure the proxy to set an appropriate `Host` header.
- If you see caching issues during development, use DevTools "Disable cache" while testing or rely on the API cache-busting `_t` param added by the client.

**CI & Testing:**
- Add tests (backend `pytest`, frontend tests) and configure a CI pipeline to run tests & linters on PRs (e.g., GitHub Actions). Commit your lockfiles (`package-lock.json`, `requirements.txt` or a pinned lock) for reproducible builds.

## Testing

### Backend Tests

```bash
cd backend
pytest
```

### Frontend Tests

```bash
cd frontend
npm test
```

## Deployment

### Backend (Vercel)

The Django backend is deployed as a separate Vercel project with the project
root directory set to `backend`. Configure the following environment variables
in the backend Vercel project; keep all credentials out of Git:

```text
DEBUG=False
SECRET_KEY=<production-only Django secret>
DATABASE_URL=<Neon PostgreSQL connection string>
DB_CONN_MAX_AGE=0
ALLOWED_HOSTS=pervasion-api.vercel.app
CORS_ALLOWED_ORIGINS=https://pervasion.vercel.app
FRONTEND_URL=https://pervasion.vercel.app
CLOUDINARY_CLOUD_NAME=<Cloudinary cloud name>
CLOUDINARY_API_KEY=<Cloudinary API key>
CLOUDINARY_API_SECRET=<Cloudinary API secret>
```

Configure SMTP environment variables as well if production email is needed.
After setting up Neon, apply Django migrations to that database and create an
admin user. See [backend/README.md](./backend/README.md) for backend setup
details.

### Frontend

1. Set `VITE_API_URL` to `https://pervasion-api.vercel.app/api` in the
   frontend Vercel project.
2. Build for production:
   ```bash
   npm run build
   ```
3. Redeploy the frontend project so the new API URL is included in the build.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
