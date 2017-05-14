Порядок установки:
   1. git clone https://github.com/sevshum/news.git
   2. скопировать app/conf/env/dev.php в app/conf/env.php
   3. создать и настроить базу данных
   4. composer install
   5. php yii install
Описание:
   Админка - /backend.php
Изначально есть 2 пользователя админа(также можно создавать новых через админку (System -> Admins)):
 admin@admin.com 123123
 manager@admin.com 123123

Управление и добавление пользователей - Content -> Users

Управление и добавление новостей - Content -> News

Шаблоны писем - System -> Mail Templates

Frontend:
Управление уведомлениями - Profile -> Noifications

Email уведомления осуществляются с помощью cron. (app/commands/NotificationsController.php)