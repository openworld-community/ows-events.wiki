## Окружение
### Linux
* Arch
```
sudo pacman -Syu && sudo pacman -S git npm docker
```
* Ubuntu. docker отдельно по [инструкции](https://docs.docker.com/desktop/install/ubuntu/)
```
sudo apt update && sudo apt-get install git npm
```
* Fedora. docker отдельно по [инструкции](https://docs.docker.com/desktop/install/fedora/)
```
sudo dnf install git nodejs
```
* Artix, замените docker- на docker-<система инициализации>
```
sudo pacman -Syu && sudo pacman -S git npm docker-
```

### Windows

* **Docker Desktop**

Вот [инструкция](https://docs.docker.com/desktop/install/windows-install/). Сил и терпения.
Работа без докера чисто теоретически возможна, но требует ещё больших сил и терпения.
* **nodejs**

Откройте терминал (win+R, в поле ввести cmd, нажать enter), вводим:
```
winget install -e --id OpenJS.NodeJS
```
* **git**

В терминале:
```
winget install -e --id Git.Git
```

### MacOS
Проще некуда:
```
brew install git node docker
```

## Тут нужно описать настройку git: токены, ide и всё такое

## Устанавливаем и запускаем проект!

### Терминал

```
git clone https://github.com/openworld-community/ows-events 
cd ows-events
npm run i
docker compose -f docker-compose.dev.yml up # Сборка и запуск проекта
```

### WebStorm
Если какой-то проект уже открыт: 
```
File > New > Project from Version Control System
```
Если это первый запуск WebStorm: 
```
Get from VSC.
```
В поле url вставляем:
```
https://github.com/openworld-community/ows-events
```
Кликаем на ОК, ждём конца скачивания и индексирования. 

***

Открываем терминал и пишем:
```
npm run i
```

***

В правом верхем углу:
```
Run/Debug Configurations > Edit Configurations... > Add new > Docker-compose
```
В Compose file выбираем файл:
```
docker-compose.dev.yml
```
Теперь жмём на треугольничек и ожидаем конца сборки.


### VS Code
Когда-нибудь потом :)

## Зачем всё это, спрашиваете вы?

В адресную строку любимого браузера вставляем:
```
127.0.0.1:3000
```
Мы на главной странице Афиши!

## Но что же дальше?
### Фронтенд
### Бэкенд
[Тык](https://github.com/openworld-community/ows-events/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%BE-%D0%BE-%D0%B1%D1%8B%D1%82%D0%B8%D0%B8-%D0%B1%D1%8D%D0%BA%D0%B5%D0%BD%D0%B4%D0%B5%D1%80%D0%B0) - вводная статья для бэкендеров
### Тестирование

