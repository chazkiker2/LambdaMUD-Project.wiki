# MUD Project Structure

- `root/`
  - `adv-project-designs/` — Informational folder with basic wireframes
  - `adv_project/` — Root Django Project
    - `__init__.py`
    - `settings.py` — highest priority configuration
    - `urls.py` — expose relevant URL paths to sub-apps and such
    - `wsgi.py` — config file that exposes the WSGI callable as a module-level variable named `application`. [Additional info here](https://docs.djangoproject.com/en/2.1/howto/deployment/wsgi/)
  - `adventure/` — Adventure App
  - `api/` — REST API App
  - `staticfiles`
  - `util`
