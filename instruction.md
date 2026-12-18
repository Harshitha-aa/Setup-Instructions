# WAYSAFE - Simple Setup Instructions

This guide explains how to install and run WAYSAFE on Windows.

WAYSAFE has two parts:

- **Frontend:** the React website, which opens in a browser.
- **Backend:** the Flask/Python API, which stores reports and calculates scores.

The project uses SQLite by default. You do not need PostgreSQL or Cloudinary for normal local development.

## 1. Install the required software

Install these before continuing:

1. **Git** - for downloading and updating the project:
   https://git-scm.com/download/win
2. **Python 3.10 or newer** - for the backend:
   https://www.python.org/downloads/
   When installing, select **Add Python to PATH**.
3. **Node.js 18 or newer** - for the frontend:
   https://nodejs.org/
   The normal **LTS** version is recommended.

After installation, open a new PowerShell window and check everything:

```powershell
git --version
python --version
node --version
npm --version
```

All four commands should show a version number.

## 2. Download the project

Open PowerShell and run:

```powershell
cd C:\Users\YOUR_USERNAME\Desktop
git clone YOUR_PROJECT_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

Replace `YOUR_PROJECT_REPOSITORY_URL` and `YOUR_PROJECT_FOLDER` with the real values.

If the project is already downloaded, open PowerShell in the project root, for example:

```powershell
cd C:\Users\INNAHAR1\Desktop\WaySafe\WaySafe
```

The project root is the folder that contains `README.md`, `package.json`, `frontend`, and `backend`.

## 3. Install the project packages

Run these commands from the project root:

```powershell
npm install
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cd ..\frontend
npm install
cd ..
```

What this does:

- `npm install` at the root installs the command used to run both parts together.
- `python -m venv venv` creates an isolated Python environment for this project.
- `pip install -r requirements.txt` installs Flask and the backend Python packages.
- `npm install` inside `frontend` installs React, Vite, maps, charts, and other website packages.

You do not need to install packages globally. If PowerShell blocks virtual environment activation, use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\backend\venv\Scripts\Activate.ps1
```

## 4. Set the security values

The project provides development defaults, but you should set private local values before development:

```powershell
$env:WAYSAFE_ADMIN_PASSWORD = "ChooseAStrongPassword!"
$env:WAYSAFE_SECRET = "Use-A-Long-Random-Secret-String"
```

Keep these environment variables private. Do not commit passwords or secrets.

With the default settings:

- Admin email: `admin@waysafe.local`
- Admin password: the value you set in `WAYSAFE_ADMIN_PASSWORD`
- If `WAYSAFE_ADMIN_PASSWORD` is not set, the temporary default is `ChangeMe!2027`

Environment variables apply only to the PowerShell window where they are set. Set them again when you open a new terminal.

## 5. Run the complete project

From the project root, run:

```powershell
npm run dev
```

This starts:

- Frontend at http://localhost:5173
- Backend at http://127.0.0.1:5000

Open http://localhost:5173 in a browser.

Keep the terminal open while using the project. Stop the project with `Ctrl+C`.

The first start creates or updates the SQLite database at `backend\data\waysafe.db`.

## 6. Run frontend and backend separately

You can also start each part in a separate terminal.

### Start the backend

From the project root:

```powershell
.\backend\venv\Scripts\Activate.ps1
$env:WAYSAFE_ADMIN_PASSWORD = "ChooseAStrongPassword!"
$env:WAYSAFE_SECRET = "Use-A-Long-Random-Secret-String"
python backend\app.py
```

The backend is available at http://127.0.0.1:5000.

### Start the frontend

Open another terminal in the project root:

```powershell
cd frontend
npm run dev
```

The frontend is available at http://localhost:5173.

## 7. Create a normal user account

1. Open http://localhost:5173.
2. Use the registration option.
3. Enter a valid email and a password with at least 8 characters.

To open the admin view, log in with:

- Email: `admin@waysafe.local`
- Password: the `WAYSAFE_ADMIN_PASSWORD` value you set

## 8. Optional Gemini photo suggestions

Photo suggestions are optional. The project also works without a Gemini API key.

Set the key in the same PowerShell window that starts the backend:

```powershell
$env:GEMINI_API_KEY = "your-Gemini-api-key"
```

Restart the backend after setting the key.

Do not put the API key in frontend code, Git, or a README.

## 9. Optional PostgreSQL database

Local development normally uses SQLite. PostgreSQL is optional.

Set the database URL before starting the backend:

```powershell
$env:WAYSAFE_DATABASE_URL = "postgresql://user:password@host/database"
```

Use a dedicated database. When this variable is set, WAYSAFE uses PostgreSQL instead of SQLite.

## 10. Optional Cloudinary photo storage

Uploaded photos use local storage by default. Cloudinary is optional.

Set the Cloudinary URL in the backend terminal:

```powershell
$env:CLOUDINARY_URL = "cloudinary://api_key:api_secret@cloud_name"
$env:WAYSAFE_PHOTO_STORAGE = "cloudinary"
```

Do not commit these values. Cloudinary photos are publicly accessible.

## 11. Run tests

From the project root:

```powershell
npm run test:backend
```

The test command uses the project virtual environment. Make sure `backend\venv` exists.

## 12. Build the frontend

To create a production website version:

```powershell
npm run build
```

The result is written to `frontend\dist`.

You can preview that build from the frontend folder:

```powershell
cd frontend
npm run preview
```

To serve the built frontend from Flask, build it first and then run:

```powershell
.\backend\venv\Scripts\Activate.ps1
python backend\app.py
```

Flask will serve the built files on http://127.0.0.1:5000.

## 13. Important folders

- `frontend\src` - frontend source code
- `frontend\public` - public frontend files
- `backend` - Flask backend source code
- `backend\data\waysafe.db` - local SQLite database
- `backend\uploads` - locally stored uploaded photos
- `backend\tests` - backend test files

## 14. Common problems

### `python` is not recognized

Reinstall Python and select **Add Python to PATH**. Close and reopen PowerShell.

### `npm` is not recognized

Reinstall Node.js LTS. Close and reopen PowerShell.

### PowerShell blocks `Activate.ps1`

Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

### The frontend cannot connect to the backend

Make sure both servers are running and use these addresses:

- Frontend: http://localhost:5173
- Backend: http://127.0.0.1:5000

Vite sends `/api` and `/uploads` requests to the Flask backend.

### A package is missing

Repeat package installation:

```powershell
cd backend
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd ..\frontend
npm install
cd ..
```

### Port 5000 or 5173 is already in use

Stop the other program using that port, or choose another backend port:

```powershell
$env:PORT = "5001"
python backend\app.py
```

If you change the backend port, update the proxy in `frontend\vite.config.js`.

## 15. Internet features

An internet connection is needed for map tiles and optional live services, including:

- OpenStreetMap routes
- Map place/address search
- Hospital lookup
- Gemini photo suggestions

WAYSAFE is a prototype. Map information, reports, and route scores are sample/test data unless clearly updated with real surveys.
