# 💰 Django Personal Expense Tracker

A personal finance management web app built with **Django**. Track your daily expenses, categorize spending, and get a clear overview of where your money goes.

## 🚀 Features

- Add, edit and delete expenses
- Categorize expenses (Food, Transport, Bills, etc.)
- View expense history and summaries
- User authentication (login/register)
- Clean and responsive UI

## 🛠️ Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript

## 📁 Project Structure

```
django-expense-tracker/
├── expenses/              # Core app (models, views, templates)
├── users/                 # Authentication
├── templates/             # HTML templates
├── static/                # CSS & JS
├── manage.py
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation & Setup

```bash
# 1. Clone the repo
git clone https://github.com/Anandh2002/django-expense-tracker.git
cd django-expense-tracker

# 2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations
python manage.py migrate

# 5. Create superuser (optional)
python manage.py createsuperuser

# 6. Run the server
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
