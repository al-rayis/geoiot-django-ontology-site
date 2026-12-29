# GeoIoT ontology site (Django)

A Django site that turns ontology files into browsable documentation: one page for each term, a machine-readable index and a merged Turtle download. It generates the pages published at [www.geoiot.org](https://www.geoiot.org/).

## Run locally

```bash
git clone https://github.com/al-rayis/geoiot-django-ontology-site.git
cd geoiot-django-ontology-site
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
DJANGO_DEBUG=true python manage.py runserver
```

Open <http://127.0.0.1:8000/ontology/>.

## Endpoints

| Path | What it returns |
|---|---|
| `/ontology/` | Term list |
| `/ontology/<slug>/` | One page for each term |
| `/ontology/terms.json` | Machine-readable index |
| `/ontology/ontology.ttl` | Merged ontology in Turtle |

## Configuration

Copy the names from `.env.example` into your environment.

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Required in production |
| `DJANGO_DEBUG` | `true` for local work, `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names |

The ontology files are in `ontology_sources/`.

## Deploy to Google Cloud Run

```bash
gcloud run deploy geoiot-ontology-site \
  --source . \
  --region europe-west2 \
  --allow-unauthenticated \
  --set-env-vars DJANGO_SECRET_KEY=REPLACE_ME,DJANGO_DEBUG=False,DJANGO_ALLOWED_HOSTS=your-domain
```

## Author

[Abdelrhman Rayis](https://alrayis.com), PhD researcher in the School of Computing and Mathematics, Keele University.
