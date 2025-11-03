FROM ubuntu:22.04

ENV MLFLOW_SERVER_HOST=0.0.0.0
ENV MLFLOW_SERVER_PORT=5030
ENV MLFLOW_SERVER_WORKERS=10
ENV MLFLOW_TRACKING_URI=http://0.0.0.0:5030
ENV MLFLOW_EXPERIMENT_NAME=Refactor_Chatbot

EXPOSE ${MLFLOW_SERVER_PORT}

WORKDIR /app

RUN apt-get update && apt-get install -y python3 python3-pip \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN pip install mlflow==2.14.1  # (you can adjust version if needed)

CMD ["sh", "-c", "mlflow server --host ${MLFLOW_SERVER_HOST} --port ${MLFLOW_SERVER_PORT} --backend-store-uri sqlite:///mlflow.db"]
