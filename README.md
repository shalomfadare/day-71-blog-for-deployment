# Flask Blog with User Authentication

A multi-user blog built with Flask. Anyone can read posts, registered users can comment, and only the admin (the first registered user) can edit or delete posts.

> **This is a practice project.** It is my Day 71 project from Dr. Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*. The course supplied the project brief, the starter files and the TODO prompts. I worked through them to practise Flask, SQLAlchemy relationships, authentication and deployment. I am keeping it public as an honest record of what I learned and where I still need to improve (see [Known limitations](#known-limitations)).
>
> What I changed or added beyond the course: [fill in, e.g. the DiceBear avatars, anything you restructured]

**Live demo:** [add URL] (hosted on [platform])

## Features

- Registration and login, with passwords hashed using Werkzeug (PBKDF2-SHA256)
- Session handling with Flask-Login
- Admin-only editing and deletion of posts, using a custom `admin_only` decorator
- Logged-in users can comment on posts
- Relational data model with Users, BlogPosts and Comments linked by foreign keys (SQLAlchemy 2.0 `Mapped` style)
- Rich-text post editing with CKEditor
- Generated user avatars from the DiceBear API
- Configuration through environment variables, falling back to SQLite for local development

## Tech stack

Python, Flask, Flask-SQLAlchemy (SQLAlchemy 2.0), Flask-Login, Flask-WTF / WTForms, Flask-CKEditor, Bootstrap-Flask (Bootstrap 5), Werkzeug. SQLite locally; [production database] when deployed.

## Data model

- A **User** has many **BlogPosts** and many **Comments**.
- A **BlogPost** belongs to one User (its author) and has many Comments.
- A **Comment** belongs to one User and one BlogPost.

## Run locally

```bash
git clone [repo URL]
cd [repo folder]
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
export SECRET_KEY="change-this"  # Windows PowerShell: $env:SECRET_KEY="change-this"
python main.py
```

Then open http://127.0.0.1:5000. The first account you register becomes the admin.

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `SECRET_KEY` | Yes | Signs session cookies |
| `DB_URI` | No | Database connection string. Defaults to `sqlite:///posts.db` |

## Deployment

Deployed on [platform] with `SECRET_KEY` and `DB_URI` set as environment variables. [Add one line on how it is started, e.g. the gunicorn command.]

## What I learned

- Modelling one-to-many relationships and back-references in SQLAlchemy
- Why passwords are hashed, never stored in plain text, and how hashes are verified at login
- The difference between authentication (who you are) and authorisation (what you may do), and writing a decorator for the second
- Keeping configuration out of the code so the same app can run on SQLite locally and another database when deployed

## Known limitations

Things I know are not right yet, and what I would do next:

- **Unprotected "new post" route.** `/new-post` does not use `@admin_only`, so any logged-in user can create posts. It should be admin-only like edit and delete.
- **Password column is too short.** It is `String(40)`, but a PBKDF2 hash is roughly 100 characters. SQLite does not enforce the limit; stricter databases such as PostgreSQL will reject it. It should be longer (255).
- **Hard-coded admin check.** The admin is whichever user has `id == 1`, and anonymous visitors reaching an admin route get a server error instead of a 403.
- **Delete is a plain GET link.** Destructive actions should be POST requests with CSRF protection.
- **Deleting a post with comments is not handled.** There is no cascade rule on the relationship.
- **No automated tests.**

## Acknowledgements

Course: *100 Days of Code: The Complete Python Pro Bootcamp* by Dr. Angela Yu. The front-end templates and styling are based on the course's starter files.
