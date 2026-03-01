<div align="center">
  <img src="static/img/logo.svg" alt="GrandLine Cinema Logo" width="200"/>
  <h1>GrandLine Cinema</h1>
  <p><strong>The Pirate Movie Hub - A modern, feature-rich movie recommendation platform</strong></p>

  <!-- Badges -->
  <p>
    <a href="https://www.python.org/">
      <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python Version">
    </a>
    <a href="https://www.djangoproject.com/">
      <img src="https://img.shields.io/badge/Django-4.x-092E20.svg" alt="Django Version">
    </a>
    <a href="https://htmx.org/">
      <img src="https://img.shields.io/badge/HTMX-1.9+-336699.svg" alt="HTMX">
    </a>
  </p>
</div>

---

## Overview

**GrandLine Cinema** offers a sleek, "Netflix-style" browsing experience. Enjoy an immersive hero slider, real-time interactions, and personalized user profiles—all powered by a robust backend and an ultra-fast frontend.

## Key Features

### Immersive UI/UX
- **Cinematic Hero Slider:** A responsive, full-screen featured movie slider with video trailers and a smooth vignette effect.
- **Glassmorphism Design:** Modern, translucent UI elements for a premium feel.
- **Responsive Layout:** Fully optimized for desktop, tablet, and mobile devices.

### Discovery & Interaction
- **Smart Search:** Real-time search with **Voice Command** support ("Search for...") powered by HTMX and Web Speech API.
- **"Surprise Me" Machine:** A fun, slot-machine style random movie picker.
- **Advanced Navigation:** Browse efficiently by Genre (Action, Drama, etc.) and Language.
- **TV Shows Integration:** Browse popular TV shows fetched dynamically from external APIs.

### User Personalization
- **Custom Profiles:** Fully customizable user profiles with avatars and personal bios.
- **Watchlist & Favorites:** Save movies to your personal collections with a single click.
- **Community Engagement:** Interactive comments system to share your thoughts on movies.

## Tech Stack

**Backend**
- Python 3
- Django 4.x
- SQLite (Default) / PostgreSQL-ready

**Frontend**
- HTML5 & CSS3 (Modular)
- JavaScript (ES6+)
- **HTMX:** For seamless, SPA-like interactions without full page reloads
- **Swiper.js:** Touch-enabled, responsive sliders
- **jQuery:** Efficient DOM manipulation and effects

---

## Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd MovieRecommendation
```

### 2. Set Up Virtual Environment
Using an isolated environment is highly recommended.

**Linux/macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Setup
Apply migrations to build the database schema.
```bash
python manage.py migrate
```

### 5. Create Admin User
Set up a superuser to manage the platform:
```bash
python manage.py createsuperuser
```

### 6. Run the Development Server
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` in your browser.

---

## Project Structure

```text
MovieRecommendation/
├── imdb_project/      # Main Django project settings
├── movie/             # Core application logic
│   ├── models.py      # Database schemas (Movie, Profile, Comment)
│   └── views.py       # Business logic and request handlers
├── templates/         # HTML templates
│   ├── auth/          # Login & Signup pages
│   ├── movies/        # Movie lists and details
│   ├── pages/         # Static pages and User profiles
│   └── partials/      # Reusable HTMX components
├── static/            # Static assets
│   ├── css/           # Modular stylesheets
│   └── js/            # Custom scripts and libraries
└── db.sqlite3         # Default database
```

## Docker Support

This project includes Docker configuration for easy deployment.
```bash
# Build and run with Docker Compose
docker-compose up -d --build
```

---

## Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request