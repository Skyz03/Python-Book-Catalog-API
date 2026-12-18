# Book Catalog API: Django REST Framework

The backend half of a full-stack book catalog. A **Django REST Framework** API with full CRUD for books, and CORS set up for the [Next.js frontend](https://github.com/Skyz03/Next-Book-Catalog-Frontend).

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?logo=django&logoColor=white)

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/books/` | List books |
| POST | `/api/books/` | Create a book |
| GET | `/api/books/{id}/` | Get one book |
| PUT / PATCH | `/api/books/{id}/` | Update a book |
| DELETE | `/api/books/{id}/` | Delete a book |

## Data model

```python
class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    description = models.TextField()
    published_date = models.DateField()
```

## Built with

- A `ModelViewSet` and router, for CRUD with very little code
- `ModelSerializer` for validation and serialisation
- `django-cors-headers` so the Next.js frontend can call the API
- The Django admin for managing books

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install django djangorestframework django-cors-headers
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin
python manage.py runserver
```

The API runs at `http://localhost:8000/api/`.
