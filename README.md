# Insider News

Django news site with categories, search, comments, likes, and member profiles. Articles are managed through Django Admin.

```bash
python -m pip install -r requirements.txt
export DEBUG=1
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [the site](http://127.0.0.1:8000) or [Django Admin](http://127.0.0.1:8000/admin/). For deployment, set `SECRET_KEY` and `ALLOWED_HOSTS` through the environment and leave `DEBUG` off.
