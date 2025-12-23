# syntax=docker/dockerfile:1

FROM python:3.13 AS dtp_base

WORKDIR /app
COPY . .
RUN pip install --upgrade pip
RUN pip install -r ./requirements.txt

FROM dtp_base AS dtp_deploy

RUN python -m alembic upgrade head
CMD ["python", "main.py"]

FROM dtp_base AS dtp_development

