# Kafe' Druze

Website for a georgian café in Oslo. You can look at the menu and book a table. Bookings get saved to a MySQL database, and there's an admin page to see all of them.

## Stack

- **Backend:** Python / Flask
- **Database:** MySQL via PyMySQL
- **Frontend:** Jinja2 templates, CSS, vanilla JS

## Pages

- `/` – landing page with an about section and contact info in the footer
- `/bestilling` – reservation page with a calendar and time picker
- `/admin/bookings` – shows all bookings, newest first

## Folder structure

```
Kafe_Druze/
├── static/
│   ├── css/style.css
│   ├── js/calendar_script.js
│   ├── images/
│   └── PDF's/Kafe' Druze Menu.pdf
├── templates/
│   ├── index.html
│   ├── bestilling.html
│   ├── bekreftelse.html
│   └── admin_bookings.html
├── app.py
├── db_config.py
└── requirements.txt
```

## Running it

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Opens at `http://127.0.0.1:5000`.

Before running, update `DB_CONFIG` in `db_config.py` with your MySQL credentials. You don't need to set up the database manually — the `bookings` table is created automatically when the app starts for the first time.

---

*VG2 IM 2026*
