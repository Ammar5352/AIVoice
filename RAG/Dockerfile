FROM python:3.12-slim

WORKDIR /app

# Copy requirements if you have them
# COPY requirements.txt .

# Copy your application code
COPY . .

RUN pip install --no-cache-dir -r requirements.txt
CMD ["python", "main.py"]