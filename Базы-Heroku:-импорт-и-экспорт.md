# Экспортировать данные из базы [Heroku][1]

Cделать дамп удаленной базы:

    pg_dump --host=<host> --port=<port> --username=<user> --password --dbname=<database> > dump.sql

Создать локальную базу и пользователя с правами на нее посредством [PostgreSQL][2].

Импортировать данные из `dump.sql` в созданную базу данных:

    psql -U <user> -d <database> –f dump.sql

# Импортировать данные в базу [Heroku][1]

Сделать дамп локальной базы:

    pg_dump -Fc --no-acl --no-owner -h localhost -U <user> <database> > anyname.dump

Выложить `anyname.dump` на удаленный ресурс, например, [Dropbox][3]. Получая ссылку на файл, размещенного на [Dropbox][3], следует обратить внимание на формат [ссылки][4]. Пример формата ссылки, необходимого для дальнейших настроек:

    https://www.dropbox.com/s/path/to/file/anyname.dump?dl=1

Экспортировать `anyname.dump` в базу данных [Heroku][1]:

    heroku pg:backups restore '<ссылка на файл>' DATABASE_URL -a <название heroku-приложения>

В процессе выполения команды будет предложено еще раз ввести `<название heroku-приложения>`.

[1]: https://dashboard.heroku.com
[2]: http://www.postgresql.org/
[3]: https://www.dropbox.com/help
[4]: https://www.dropbox.com/ru/help/201