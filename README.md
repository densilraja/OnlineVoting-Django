# Online Polling and Voting System

A web app for running an election online, built with Django. An administrator sets up
positions and candidates and watches the results; voters sign in, verify their phone
number with a one-time code (OTP), and cast their ballot once.

<!-- TODO(Densil): add screenshots of the voter ballot and the admin dashboard, and the live link if it's deployed. -->

## Features

**Voters**
- Register and sign in with email and password
- Verify their phone number with an OTP sent by SMS (can be switched off for testing)
- See the ballot, with each position's limit on how many candidates they can pick
- Preview their choices before submitting; each voter can vote only once

**Administrator**
- Dashboard with charts of the votes
- Add, view, update and delete voters, positions and candidates (with photo and bio)
- Set the ballot title and the order of positions on the ballot
- View all votes, reset them, and download the results as a PDF

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Python, Django 4.2 |
| Database | SQLite by default (a MySQL block is ready, commented out, in `settings.py`) |
| Front end | Django templates, AdminLTE (Bootstrap and jQuery), Chart.js, DataTables, toastr |
| SMS | Multitexter API, called with `requests` |
| Deployment | Gunicorn and WhiteNoise, with a `Procfile` for Heroku-style hosts |

## Project structure

```
e_voting/        # project settings and root URLs
account/         # custom user model (email login), login, register, logout, access middleware
administrator/   # admin dashboard, voters, positions, candidates, ballot settings, results
voting/          # models (Voter, Position, Candidate, Votes), OTP verification, ballot, voting
static/          # CSS, JS and theme files
Procfile         # gunicorn e_voting.wsgi
```

Users have one of two roles: Admin or Voter. Middleware sends each role to its own
dashboard and keeps voters out of admin pages.

## Run locally

```bash
git clone https://github.com/densilraja/OnlineVoting-Django.git
cd OnlineVoting-Django
python -m venv venv
source venv/bin/activate          # on Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install Pillow                # needed for candidate photos; not in requirements.txt yet
python manage.py migrate
python manage.py createsuperuser  # this account signs in as the administrator
python manage.py runserver
```

Open `http://127.0.0.1:8000`, sign in as the administrator, then add positions and
candidates. Voters register from the sign-in page.

### Settings

| Environment variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Django secret key. Set it for any real deployment |
| `SMS_EMAIL`, `SMS_PASSWORD` | Multitexter account used to send OTPs |

`.env.example` lists them. In `e_voting/settings.py`, `SEND_OTP = False` skips sending
SMS; the OTP is then `0000`. Set it to `True` to send real codes.

Before deploying, also set `DEBUG = False` and limit `ALLOWED_HOSTS` to your domain.

## Known issues

- The PDF results view (`administrator/views.py`, `PrintView`) extends `PDFView` from
  `django-renderpdf`, but that import is commented out and the package isn't in
  `requirements.txt`, so the app may fail to start until the import and the package are
  added back.
- `Pillow` is missing from `requirements.txt` (see the install step above).
