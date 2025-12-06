FROM alpine:latest

RUN apk -U upgrade && apk update &&\
    apk add --no-cache python3 py3-pip tzdata && \
    mkdir -p /code/app && \
    adduser -D benjo && \
    chown -R benjo:benjo /code

ENV TZ America/Chicago

WORKDIR /code

# USER benjo

# COPY ./src /code

CMD ["sh"]