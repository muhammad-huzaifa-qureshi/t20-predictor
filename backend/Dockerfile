FROM python:3.14-slim

WORKDIR /app

# xgboost needs the OpenMP runtime, which the slim image does not include
RUN apt-get update \
    && apt-get install -y --no-install-recommends libgomp1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# only what the API needs at runtime (tests and venv stay out)
COPY app.py .
COPY models ./models
COPY constants.py .

EXPOSE 5000

# listen on 0.0.0.0 so the port mapping can reach Flask from outside the container
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "5000"]
