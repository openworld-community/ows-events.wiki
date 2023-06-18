## Окружение
### Linux
* Arch
```
sudo pacman -Syu && sudo pacman git npm docker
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
sudo pacman -Syu && sudo pacman git npm docker-
```

### Windows

#### Docker Desktop
[Инструкция](https://docs.docker.com/desktop/install/windows-install/). Сил и терпения.
Работа без докера чисто теоретически возможна, но требует ещё больших сил и терпения.
#### nodejs
Откройте терминал (win+R, в поле ввести cmd)
```
winget install -e --id OpenJS.NodeJS
```
#### git
В терминале:
```
winget install -e --id Git.Git
```

### MacOS

```
brew install git node docker
```

## Собираем проект!

### Терминал

