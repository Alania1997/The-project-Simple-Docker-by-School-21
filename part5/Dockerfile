FROM nginx:latest

# Устанавливаем необходимые пакеты
RUN apt-get update && \
    apt-get install -y \
        libfcgi-dev \
        gcc \
        spawn-fcgi && \
    rm -rf /var/lib/apt/lists/*

# Копируем конфигурацию и скрипты
COPY nginx.conf /etc/nginx/nginx.conf
COPY build.sh /home/part5/build.sh
COPY hello.c /home/part5/hello.c

# Создаем нужные директории и назначаем права
RUN mkdir -p /var/cache/nginx/client_temp /var/cache/nginx/proxy_temp /var/run/nginx && \
    chown -R nginx:nginx /var/cache/nginx /var/run/nginx /var/log/nginx /etc/nginx/nginx.conf /home/part5

# Компилируем FastCGI-приложение
RUN gcc /home/part5/hello.c -lfcgi -o /home/part5/hello.fcgi

# Устанавливаем рабочую директорию
WORKDIR /home/part5/

# Запуск FastCGI-сервера и Nginx
ENTRYPOINT ["sh", "./build.sh"]

