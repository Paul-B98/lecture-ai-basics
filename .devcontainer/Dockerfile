FROM ghcr.io/astral-sh/uv:0.13.6 as uv
FROM python:3.15.2-trixie
COPY --from=uv /uv /uvx /bin/

ENV PYTHONUNBUFFERED 1