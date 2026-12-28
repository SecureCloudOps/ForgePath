FROM python:3.12.16-alpine3.23@sha256:9a7b46da82fe49a9118e0aa7e35ac3b831aa53ad4f4ebf3e16654732bc958a62

# Apply pinned Alpine security fixes not yet included in the upstream image.
RUN apk add --no-cache --upgrade \
      busybox=1.37.0-r34 \
      busybox-binsh=1.37.0-r34 \
      krb5-libs=1.22.5-r0 \
      libcrypto3=3.5.10-r0 \
      libssl3=3.5.10-r0 \
      sqlite-libs=3.54.1-r1 \
      ssl_client=1.37.0-r34

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir --disable-pip-version-check \
      --root-user-action=ignore -r requirements.txt
COPY --chown=10001:10001 app ./app

USER 10001:10001
EXPOSE 8080
CMD ["python", "-m", "uvicorn", "app.main:app", "--host=0.0.0.0", "--port=8080", "--no-access-log"]
