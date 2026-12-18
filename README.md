# Helpdesk — приложение для автоматизации ИТ-отдела

## О проекте

Helpdesk — веб-приложение для регистрации и обработки заявок пользователей в ИТ-отделе. Приложение позволяет сотрудникам создавать заявки и отслеживать их выполнение, а ИТ-специалистам — назначать исполнителей и изменять статусы.

**Автор:** Вильчес Селянин Кристиан
**Группа:** ПИ402

## Основные технологии

- Python
- Django
- SQLite
- HTML, CSS, Bootstrap
- Git, GitHub

## Запуск (Windows PowerShell)

    py -m venv venv
    venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    python manage.py makemigrations helpdesk
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

