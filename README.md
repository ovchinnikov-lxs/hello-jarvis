# hello-jarvis

Простая Hello World страничка (статический HTML на nginx). Деплоится в Coolify на домашнем сервере
(проект `test`, Dockerfile build pack), публикуется на `127.0.0.1:8090` сервера.

Локально: `docker build -t hello-jarvis . && docker run --rm -p 8080:80 hello-jarvis`

![Скриншот](screenshot.png)
