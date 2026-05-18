FROM python:3.10-slim

WORKDIR /app

# Copy and install dependencies first (Docker cache optimization)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app code
COPY ./app/ .

ENV MODEL_API_BASE_URL=http://localhost:8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]
