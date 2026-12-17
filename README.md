# Django starter

[![Open in RunCode](https://runcode-app-public.s3.amazonaws.com/images/dark_btn.png)](https://runcode.io/ide/?repo=https://github.com/runcode-io/django-hello-world)

A new Django project with its database ready. Open it in a RunCode workspace and it starts by itself; the terminal shows its address.

Anywhere else:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py migrate
.venv/bin/python manage.py runserver
```

It is on port 8000. For the admin pages, run `.venv/bin/python manage.py createsuperuser` and open `/admin/`.
