FROM python:3.14
WORKDIR /app
COPY requirements.txt .
COPY *.py .
RUN pip install -r requirements.txt
EXPOSE 8080
# ENV CART_HOST=cart \
#     CART_PORT=8080 \
#     USER_HOST=user \
#     USER_PORT=8080 \
#     AMQP_HOST=rabbitmq \
#     AMQP_USER=roboshop \
#     AMQP_PASS=roboshop123
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]
