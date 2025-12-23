FROM python:alpine AS builder

WORKDIR /install

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# This Dockerfile sets up a Python application using an Alpine Linux base image.

FROM python:alpine

WORKDIR /app

COPY --from=builder /install /usr/local/

COPY . .

EXPOSE 5000

#CMD ["python", "app.py"]

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]

