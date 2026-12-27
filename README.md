# Django Tweet App

Microblogging web application built with Python and Django featuring user authentication, tweet feeds, and CRUD operations.

## Key Features

- **User Authentication:** Account registration (`UserCreationForm`), login, and logout flows using Django's built-in auth system.
- **Tweet Feed & Creation:** Public feed listing all tweets and login-protected tweet posting (`@login_required`).
- **Form Handling:** Demonstrates standard view handling alongside Django `Form` and `ModelForm` patterns.
- **Author-Scoped Deletion:** Users can delete only tweets they created (`request.user == tweet.username`).

## Tech Stack

- **Backend:** Python, Django 6.0
- **Frontend:** Django Templates, HTML5, CSS3
- **Database:** SQLite

## Project Structure

```text
django-tweet-app/
├── djangotweet/
│   ├── djangotweet/   # Project settings, URLs, WSGI/ASGI
│   ├── tweetapp/      # Tweet model, forms, views, URLs, templates, static files
│   ├── templates/     # Shared layout & auth registration templates
│   └── manage.py
└── requirements.txt
```

## Local Setup

```bash
git clone https://github.com/umutayhan99/django-tweet-app.git
cd django-tweet-app

python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

pip install -r requirements.txt
cd djangotweet
python manage.py migrate
python manage.py runserver
```
