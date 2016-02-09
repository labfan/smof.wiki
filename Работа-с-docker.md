docker - штука для быстрого создания нужного окружения.  
вводная - https://habrahabr.ru/post/253877/

***
**запуск докера** мускуля (персоны) с указанием монтируемой диры для баз
```
docker run --name flab-percona -v /mnt/mysql/data:/var/lib/mysql -e MYSQL_USER=root -e MYSQL_ROOT_PASSWORD=mysqldev -p 3306:3306 percona:5.6
```

***
**войти в докер** (в принципе нужно редко, но иногда нужно - например - что бы залить базу в запущенный контейнер)
```
docker exec -it container_name /bin/bash
```
запускается консоль под рутом внутри докера.