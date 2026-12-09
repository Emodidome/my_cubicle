# Mayowa's portfolio

A minimal portfolio landing page. I've been involved in a lot of stuff and each time people wanna see smth, I be digging thru my galleries and what not. 
No more of that. Keeping it real basic for now. 

Flask renders the page locally from `templates/index.html`; GitHub Pages publishes a static copy because it does not run Flask.


Note to self on GitHub hosting. 

## Publish with GitHub Pages

1. Push this project to a GitHub repository on the `main` branch.
2. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**.
3. The included workflow copies the template and stylesheet into a static `site/` artifact, then deploys it on each push to `main`. The deployment URL appears in the workflow run and in the Pages settings.

The virtual environment is excluded from Git. The Pages workflow publishes only the generated `site/` artifact, not the Flask app or Python environment.
