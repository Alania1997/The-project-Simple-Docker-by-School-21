FROM nginx

# Копируем конфигурацию Nginx и исходные файлы
COPY nginx.conf /etc/nginx/nginx.conf
COPY hello.c build.sh /home/

# Устанавливаем необходимые зависимости и очищаем кэш
RUN apt-get update && \
    apt-get install -y libfcgi-dev gcc spawn-fcgi && \
    rm -rf /var/lib/apt/lists/* && \
    chmod +x /home/build.sh  # Даем права на выполнение скрипта

# Создаем пользователя для выполнения приложения
RUN groupadd --system myuser && \
    useradd --system --gid myuser --no-create-home --home /nonexistent --shell /bin/false myuser

# Устанавливаем рабочую директорию
WORKDIR /home/

# Меняем владельца файлов
RUN chown -R myuser:myuser /home/

# Устанавливаем пользователя
USER myuser

# Запускаем скрипт для сборки и запуска
ENTRYPOINT ["sh", "./build.sh"]
