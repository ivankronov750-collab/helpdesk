# helpdesk — ЛР №0 (Django)

Исходный код проекта по лабораторной работе №0. Нужен Python 3.12+.

## Запуск (Windows PowerShell; на Linux/macOS: python3 и source venv/bin/activate)

    py -m venv venv
    venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    python manage.py makemigrations helpdesk
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

Затем откройте: http://127.0.0.1:8000/ , /admin/ , /hello/ , /tickets/

После установки по желанию обновите requirements.txt: `python -m pip freeze > requirements.txt`
