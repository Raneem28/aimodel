FROM python:3.10-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy app code
COPY ./app/ .

# Copy the ML model file (critical — app loads this on startup)
COPY ./model/ ./model/

ENV MODEL_FILENAME=house_price_prediction_model.joblib

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]
