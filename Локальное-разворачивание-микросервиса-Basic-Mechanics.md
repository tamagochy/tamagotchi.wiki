# Перед началом #
 * Установить Docker Toolbox ([инструкция](https://docs.docker.com/toolbox/toolbox_install_windows/))
 * Установить Docker Compose (инструкция ниже)

# Установка Docker Compose #
1. Скачать исполняемый файл для своей операционной системы с [этой страницы](https://github.com/docker/compose/releases/tag/1.22.0)
2. Создать директорию и поместить туда скачанный файл
3. Переименовать файл в **docker-compose.exe**
4. Добавить путь до созданной директории в переменную окружения **Path**

# Разворачивание приложения #
1. Скачать [docker-compose](https://github.com/tamagochy/tamagotchi-basic-mechanics/blob/master/docker/compose/application/docker-compose.yml) файл в любую директорию
2. В корне с docker-compose файлом выполнить следующую команду:
```
docker-compose up -d
```

Для остановки приложения выполнить:
```
docker-compose down
```