# Deliberately vulnerable demo app. It runs only on an internal Docker network (no published port).
FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY app.py .
USER nobody
EXPOSE 5000
CMD ["python", "app.py"]
