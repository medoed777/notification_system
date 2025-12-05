# Notification system

## Описание

Сервис для отправки уведомлений пользователям через Email, SMS и Telegram.

## Технологический стек

- Python 3.8+
- Django 3+
- DRF 3.10+
- PostgreSQL 10+

## Функциональность

Пользователь может получать уведомления через:
* Email
* SMS
* Telegram

Нужно обеспечить надежную доставку - если один способ не сработал, попробовать другой.

## Установка

1. Клонируйте репозиторий:
> git clone https://github.com/medoed777/notification_system.git

> cd notification_system
2. Создайте и активируйте виртуальное окружение:
> python -m venv venv

> source venv/bin/activate  # Для Windows используйте: venv\Scripts\activate

3. Установите зависимости:
> pip install -r requirements.txt
 
4. Примените миграции:
>python manage.py migrate

5. Запустите сервер:
> python manage.py runserver

Теперь вы можете открыть приложение по адресу [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) 
для доступа к админ-панели и [http://127.0.0.1:8000/api/](http://127.0.0.1:8000/api/) для доступа к API.