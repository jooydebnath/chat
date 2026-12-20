# Chat — Django + Channels

A real-time chat lobby built with Django and Django Channels. The `chat` app serves the lobby page at the root URL and includes a WebSocket consumer and routing setup for live messaging.

## Tech

- Python 3.8 · Django · Django Channels (see `Pipfile`)
- ASGI entrypoint in `mywebsite/asgi.py`; WSGI in `mywebsite/wsgi.py`

## Setup

Using Pipenv (recommended):

```bash
pipenv install
pipenv shell
```

Or with a plain virtualenv:

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install django channels
```

## Run

```bash
python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

For WebSocket connections, serve the app with an ASGI server (e.g. Daphne) pointed at `mywebsite.asgi`; the consumer lives in `chat/consumers.py` and routes in `chat/routing.py`.

## Project structure

```
chat/         Lobby view, models, consumers, routing, URLs
mywebsite/    Project settings, root URLs, WSGI/ASGI entrypoints
manage.py     Django CLI entrypoint
```

Admin panel: `/admin/` (create a superuser with `python manage.py createsuperuser`).

## License

Personal project — all rights reserved.
