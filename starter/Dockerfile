FROM python:3.14-slim
WORKDIR /app

# TODO: Установите зависимости из requirements.txt

# TODO: Скопируйте файлы, нужные серверу во время работы, включая расписание

# TODO: Задайте команду запуска сервера так, чтобы он принимал соединения извне контейнера
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY server.py tools.py schedule.json ./
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]