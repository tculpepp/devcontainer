########## Global Vars ##########
ARG GLOBAL_VENV=/opt/venv
ARG BUILD_ENV=prod

########## Build Base ##########
FROM alpine:latest AS builder
ARG GLOBAL_VENV

RUN apk -U upgrade && apk update &&\
  apk add --no-cache python3 py3-pip

# Create the python virtual env
RUN echo ${GLOBAL_VENV}
RUN python -m venv "${GLOBAL_VENV}"
ENV PATH="${GLOBAL_VENV}/bin:$PATH"
COPY requirements.txt* .
RUN set -x -e;\
if [ -f requirements.txt ]; then\
  pip install -r requirements.txt \
  echo "✅ requirements installed";\
fi

########## Build Dev ##########
FROM alpine:latest AS dev_stage
ARG GLOBAL_VENV

ENV PATH="${GLOBAL_VENV}/bin:$PATH"
COPY --from=builder ${GLOBAL_VENV} ${GLOBAL_VENV}

########## build prod ##########
FROM alpine:latest AS prod_stage
ARG GLOBAL_VENV

COPY --from=builder ${GLOBAL_VENV} ${GLOBAL_VENV}
ENV PATH="${GLOBAL_VENV}/bin:$PATH"

RUN apk -U upgrade && apk update &&\
  apk add --no-cache python3 py3-pip
# copy and build the app
RUN mkdir /app
COPY . /app
RUN python -m pip install /app

########## copy files ##########
FROM ${BUILD_ENV}_stage AS copy_stage

########## build final ##########
FROM alpine:latest AS final
ARG GLOBAL_VENV
ARG BUILD_ENV

COPY --from=copy_stage ${GLOBAL_VENV} ${GLOBAL_VENV}
ENV PATH="${GLOBAL_VENV}/bin:$PATH"
ENV VIRTUAL_ENV=${GLOBAL_VENV}
ENV BUILD_ENV="${BUILD_ENV}"

RUN apk add --no-cache python3 py3-pip tzdata &&\
  mkdir -p /app && \
  adduser -D benjo && \
  chown -R benjo:benjo /app &&\
  chown -R benjo:benjo ${GLOBAL_VENV}

WORKDIR /app

ENV TZ=America/Chicago

USER benjo

CMD ["sh"]