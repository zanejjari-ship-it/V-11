# Watch Your Medicinal Drugs - Interactive openFDA Dashboard

This project is a no-build static web dashboard that closely follows the Tableau Public WYMD layout while keeping the web-application features needed for the assignment: search, filters, refresh logic, clickable cross-filtering, custom hovers, and a searchable data table.

## Files

- `index.html` - dashboard structure
- `styles.css` - WYMD-inspired beige poster styling and interactive layout
- `app.js` - data fetching, search/filter logic, charts, and table rendering
- `config.js` - Supabase URL and publishable key for the deployed frontend
- `data/sample_data.json` and `sample_data.json` - fallback sample data
- `database/full_setup.sql` - Supabase table creation and sample seed data
- `scripts/refresh_openfda_data.py` - Python data pipeline that pulls openFDA/FAERS data, cleans it, aggregates it, and upserts it to Supabase
- `executive_summary.md` and `executive_summary.pdf` - one-page executive summary

## Netlify deployment

Use these settings:

```text
Build command: echo No build required for static WYMD dashboard
Publish directory: .
Base directory: leave empty
```

No npm install, no Vite build, and no Netlify Functions are required.

## Supabase frontend configuration

Open `config.js` and replace the placeholder values:

```js
window.WYMD_CONFIG = {
  supabaseUrl: "https://YOUR_PROJECT_ID.supabase.co",
  supabaseAnonKey: "YOUR_PUBLISHABLE_OR_ANON_KEY"
};
```

Use the Supabase project URL without `/rest/v1`. Use the publishable/anon key, not the secret/service-role key.

## Database setup

Run the SQL file in Supabase SQL Editor:

```text
database/full_setup.sql
```

This creates the dashboard tables and inserts sample rows.

## Python refresh pipeline

The script uses environment variables:

```text
SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SECRET_OR_SERVICE_ROLE_KEY
OPENFDA_API_KEY=optional
```

Then run:

```bash
python scripts/refresh_openfda_data.py
```

The script automatically identifies the latest available openFDA/FAERS received-date value, builds a rolling 12-month extraction window, cleans the nested records, aggregates dashboard-ready tables, and upserts them into Supabase. You can still override the window manually with OPENFDA_START_DATE and OPENFDA_END_DATE when needed.

## Important limitation

FAERS/openFDA reports are spontaneous safety reports. They are useful for safety-signal exploration but they do not prove causality and should not be interpreted as true incidence rates.
