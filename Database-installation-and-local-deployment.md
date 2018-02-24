# Установка

Одним из требований является установлена Microsoft SQL Server версии совместимости не ниже 100.

![image](https://user-images.githubusercontent.com/7121898/36631154-d1a79b50-1983-11e8-99ce-5cf3670cce53.png)


Желательно, если у вас конечно будет установлена последняя версия (2017-ая).  
Скачать можно тут: (это бесплатно)  
https://www.microsoft.com/ru-ru/sql-server/sql-server-downloads

Выбирать вот эту версию  
![image](https://user-images.githubusercontent.com/7121898/36631165-4f1029a4-1984-11e8-9650-964ae1f32799.png)

В инсталяторе выбираем `Installation` -> `New SQL server ...` -> `SQL server Feature Installation`
 
![](http://i.imgur.com/GOdlvmd.png)

На этапе `Features` выбираем
 * Database Engine services
 * Management Tools - Basic**

!!! Для исключения возможных проблем, не нужно устанавливать компонент `Reporting Service`, (и вообще просто так вставить все галки не зная зачем это делаете) это может привести к нежелательным последствиям

**Managment Studio для 2017-ой версии идёт отдельно.  
Скачать можно тут: https://go.microsoft.com/fwlink/?linkid=864329

Далее следует выбрать `Default instance` и использовать стандартный `Instance ID` `MSSQLSERVER`.

![](http://i.imgur.com/B1YaCAq.png)

На этапе `Database Engine Configuration` следует добавить администратором текущего пользователя нажав кнопку `Add Current User`

![](http://i.imgur.com/cUOK5Q7.png)

Для нормальной работы скриптов развертывания БД следует включить использование TCP/IP, для этого открываем `SQL Server Configuration Manager`,переходим в `SQL Server Network Configuration` и вклчюаем `TCP/IP`

![](http://i.imgur.com/zwtE6VY.png)

затем следует перезапустить службу

![](http://i.imgur.com/MJBEXI9.png)

# Разворачивание БД

Следует запустить скрипт \Deployment\_create-db.bat от администратора (!)
Он сам создаст базу.  
Если все просто без ошибок, то будет примерно следующая картина:  
![image](https://user-images.githubusercontent.com/7121898/36631215-303bc1fe-1985-11e8-8fb8-e1d994141317.png)  

Проверяем...  
![image](https://user-images.githubusercontent.com/7121898/36631230-6acfe7b4-1985-11e8-88ac-ea7cc24eb04c.png)
