# Helpdesk — система учёта заявок ИТ-отдела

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


## Как запустить

1. Клонировать репозиторий:
   `git clone ССЫЛКА_НА_РЕПОЗИТОРИЙ`

2. Перейти в папку проекта:
   `cd helpdesk`

3. Создать виртуальное окружение:
   `python -m venv venv`

4. Активировать окружение:
   `.\venv\Scripts\Activate.ps1`

5. Установить Django:
   `python -m pip install django`

6. Выполнить миграции:
   `python manage.py migrate`

7. Запустить сервер:
   `python manage.py runserver`
