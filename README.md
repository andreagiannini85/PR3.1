# Paint Control Web App (MVP)

MVP web per gestione lotti + seriali + generazione PDF Report (Paint Control Report 3.1).

## Avvio locale
```bash
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Apri: http://127.0.0.1:8000/ (login via /admin/)

## Deploy su Render
- Importa repo GitHub
- Usa `render.yaml` (Blueprint)
- Imposta variabili se vuoi (segreto, allowed hosts)
