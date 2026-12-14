# SoccioBlog – Social Blogging API

A backend-powered social blogging application built using **Python, FastAPI and SQLAlchemy**, featuring user authentication, post management and image uploads.

## 🚀 Features

- **User Authentication:** Secure user registration and login using JWT authentication.
- **User Management:** User account creation and authentication using FastAPI Users.
- **Post Management:** Create, retrieve and manage blog posts.
- **Image Uploads:** Image upload and storage integration using ImageKit.
- **RESTful APIs:** Structured API endpoints built with FastAPI.
- **Database Integration:** SQLAlchemy-based database models and queries.
- **API Documentation:** Interactive API documentation through Swagger UI.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Backend Framework | FastAPI |
| ORM | SQLAlchemy |
| Authentication | FastAPI Users, JWT |
| Database | SQLite |
| Image Storage | ImageKit |
| Data Validation | Pydantic |
| Frontend | Streamlit |
| API Documentation | Swagger UI |

## 📁 Project Structure

```text
SoccioBlog/
│
├── app/
│   ├── app.py
│   ├── db.py
│   ├── frontend.py
│   ├── images.py
│   ├── schemas.py
│   └── users.py
│
├── main.py
├── requirements.txt
├── .env.example
└── .gitignore
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sunainnaaaa/SoccioBlog.git
cd SoccioBlog
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a reference.

Add your credentials:

```env
SECRET_KEY=your_secret_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_URL=your_imagekit_url
```

Never commit your actual `.env` file or expose your secret keys.

### 5. Run the application

Start the FastAPI backend:

```bash
uvicorn main:app --reload
```

Access the interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## 📖 API Documentation

SoccioBlog provides interactive API documentation through Swagger UI, allowing developers to explore and test available endpoints.

- Swagger UI: `/docs`
- ReDoc: `/redoc`

## 🔮 Future Improvements

- Add pagination and filtering for posts.
- Implement user profile management.
- Add comments and likes functionality.
- Introduce automated testing.
- Deploy the application to a cloud platform.

## 👩‍💻 Author

**Sunaina Nath**

[GitHub](https://github.com/Sunainnaaaa)

---

Built with Python and FastAPI.
