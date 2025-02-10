# Django DRF Familiarity Task 🐍

A simple **To-Do List REST API** built with **Django** and **Django REST Framework (DRF)** as a hands-on learning exercise to understand backend API flow.

> Built as a self-study task — primarily a Frontend Developer exploring how backend APIs work end-to-end.

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.12 |
| Framework | Django 5.0 |
| API Layer | Django REST Framework 3.15 |
| Database | SQLite (dev) |
| CORS | django-cors-headers |

---

## 📦 Setup & Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/Django-DRF-Familiarity-Task.git
cd Django-DRF-Familiarity-Task

# 2. Create & activate virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations
python manage.py migrate

# 5. (Optional) Create superuser for admin panel
python manage.py createsuperuser

# 6. Start the server
python manage.py runserver
```

Server runs at: `http://127.0.0.1:8000`

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/todos/` | Get all todos |
| `POST` | `/api/todos/` | Create a new todo |
| `GET` | `/api/todos/{id}/` | Get single todo |
| `PUT` | `/api/todos/{id}/` | Update todo fully |
| `PATCH` | `/api/todos/{id}/` | Partial update |
| `DELETE` | `/api/todos/{id}/` | Delete todo |
| `PATCH` | `/api/todos/{id}/toggle/` | Toggle completed status |

---

## 📝 Request & Response Examples

### Create a Todo
```http
POST /api/todos/
Content-Type: application/json

{
  "title": "Learn Django REST Framework",
  "description": "Watch crash course and build a simple API"
}
```

**Response `201 Created`:**
```json
{
  "id": 1,
  "title": "Learn Django REST Framework",
  "description": "Watch crash course and build a simple API",
  "completed": false,
  "created_at": "2025-01-01T12:00:00Z",
  "updated_at": "2025-01-01T12:00:00Z"
}
```

### Get All Todos
```http
GET /api/todos/
```

### Toggle Completed
```http
PATCH /api/todos/1/toggle/
```

---

## 🗂️ Project Structure

```
Django-DRF-Familiarity-Task/
│
├── core/                    # Project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── todos/                   # Todo app
│   ├── models.py            # Todo model
│   ├── serializers.py       # DRF Serializer
│   ├── views.py             # API Views
│   ├── urls.py              # App URLs
│   └── admin.py             # Admin config
│
├── manage.py
├── requirements.txt
└── README.md
```

---

## 💡 What I Learned

- How Django models map to database tables
- How DRF Serializers convert models ↔ JSON
- How Generic Views (`ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`) reduce boilerplate
- How URL routing works in Django (`include`, `path`)
- The full request → URL → View → Serializer → Response cycle

---

## 🎯 Purpose

Built to understand backend API flow as a **Frontend Developer** — so I can better collaborate with backend teams and understand what's happening on the other side of the `fetch()` call.
