# BloodLink — cloud-ready academic prototype

## Local setup (macOS)
Extract the project, open its folder in VS Code, then run:

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    cp .env.example .env
    python -c 'import secrets; print(secrets.token_hex(32))'

Edit .env: set ADMIN_PASSWORD to a strong unique password and SECRET_KEY to the generated value. Leave HTTPS=0 locally. Set DATABASE_URL to the Neon PostgreSQL connection string (including sslmode=require). If left empty, SQLite is used instead. Tables are created automatically. Existing SQLite records are NOT migrated.

    python app.py

Open http://127.0.0.1:5001 and http://127.0.0.1:5001/admin. Submit fictional donor and request records, approve them, restart and confirm persistence.

## GitHub
Create an empty private repository named bloodlink. In the project terminal:

    git init
    git add .
    git status
    git commit -m "Cloud-ready BloodLink"
    git branch -M main
    git remote add origin https://github.com/YOUR_USERNAME/bloodlink.git
    git push -u origin main

Check that .env and database files are not staged. If using an existing repository, retain its remote and history instead.

## Render
Create a Python Web Service connected to the repository, branch main. Build command: pip install -r requirements.txt. Start command: gunicorn --bind 0.0.0.0:$PORT app:app. Select free instance if available. Add DATABASE_URL, ADMIN_PASSWORD, SECRET_KEY and HTTPS=1 in Environment. Deploy and open the provided URL. Test with fictional records and restart the service to verify persistence.

This is a demonstration, not a clinical service. Do not collect real patient or donor information until security, privacy, consent, retention, abuse prevention and medical workflows have been reviewed. Screening is not medical clearance. No live Neon or Render test has been performed.
