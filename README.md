# Mayowa's portfolio

A minimal portfolio landing page. Flask renders the page locally from `templates/index.html`; GitHub Pages publishes a static copy because it does not run Flask.

## Run locally

From the project folder in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python server.py
```

Open <http://127.0.0.1:5000>.

## Publish with GitHub Pages

1. Push this project to a GitHub repository on the `main` branch.
2. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
3. The included workflow copies the template and stylesheet into a static `site/` artifact, then deploys it on each push to `main`. The deployment URL appears in the workflow run and in the Pages settings.

The virtual environment is excluded from Git. The Pages workflow publishes only the generated `site/` artifact, not the Flask app or Python environment.
