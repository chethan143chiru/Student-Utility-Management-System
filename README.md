# Student Utility Management System

**Academic CRUD application · Flask + SQLite**

A local student administration prototype with separate admin and student dashboards for academic content.

## Features

- Admin and student login.
- Student registration, editing and deletion.
- Notes, tasks and class schedule management.
- Student dashboard for viewing academic information.
- Trash storage and restoration/permanent-deletion routes.

The current delete handlers also place notes, tasks and schedules into trash. Student-only trash is a desired future change, not the current behavior.

## Stack

Python, Flask, SQLite, HTML, CSS and Jinja2.

## Architecture

Browser → Flask routes → SQLite tables → Jinja2 templates.

## Setup

```bash
git clone https://github.com/chethan143chiru/Student-Utility-Management-System.git
cd Student-Utility-Management-System/Student-Utility-Management-System
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Flask
python app.py
```

Run only with fictional records in a local development environment.

## Source map

- [app.py](Student-Utility-Management-System/app.py) — database initialization, sessions and CRUD routes
- [admin](Student-Utility-Management-System/admin) — admin interface
- [student](Student-Utility-Management-System/student) — student and trash interfaces
- [static](Student-Utility-Management-System/static) — styles

## Security and next steps

This prototype contains hardcoded admin credentials, direct password comparisons and data-modifying GET routes. Before deployment, hash passwords, move credentials out of source, protect mutations with POST and CSRF controls, verify authorization and restrict trash restoration to students as intended. Do not use committed databases containing real student information.
