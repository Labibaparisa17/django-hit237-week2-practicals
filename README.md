# django-hit237-week2-practicals
Hit237 week 2 practical django project

## Installation Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Setup Virtual Environment

1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

2. **Activate the virtual environment:**
   - On Windows:
     ```bash
     .\venv\Scripts\Activate.ps1
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### Initialize the Database

Navigate to the `project_blog` directory and run migrations:

```bash
cd project_blog
python manage.py migrate
```

### Run the Development Server

Start the development server:

```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

### Stop the Development Server

Press `Ctrl+C` in the terminal to stop the server.
