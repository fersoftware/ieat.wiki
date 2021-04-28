**criar Dockerfile na raiz***
adidionar isso

```FROM ruby:3.0.0-alpine

ENV TZ America/Sao_Paulo
ENV LANG pt_BR.UTF-8
ENV LANGUAGE pt_BR.UTF-8
ENV LC_ALL pt_BR.UTF-8
ENV RAILS_ENV development
ENV NODE_ENV development

WORKDIR /ieat
EXPOSE 3000

COPY . /ieat/

RUN gem install bundler -v "$(grep -A 1"BUNDLED WITH" Gemfile.lock | tail -n 1)"
RUN apk update && apk add --no-cache build-base postgresql-dev tzdata nodejs yarn git
RUN yarn install --check-files
RUN bundle install
CMD ["./scripts/server.sh"]
```

* Criar a pasta scripts na raiz e dentro desta pasta criar o arquivo server.sh.
* Deixe ele como executavel digitar: chmod 775 server.sh.
* editar ele e colocar o seguinte comando:

```#!/usr/bin/env sh

#Statirting puma server
bundle exec puma -C config/puma.rb
```
* sudo docker build -t dio_ieat .

### Checando a imagem
```
fersoft@DESKTOP-9C6VMVN:~/ieat$ sudo docker images | grep dio_
dio_ieat      latest         e1319ce358f3   15 seconds ago   950MB
fersoft@DESKTOP-9C6VMVN:~/ieat$

```
### Saber o que está rodando
```
fersoft@DESKTOP-9C6VMVN:~/ieat$ sudo docker ps
CONTAINER ID   IMAGE             COMMAND                  CREATED         STATUS                  PORTS                                       NAMES
59c74a73de28   dio_ieat          "./scripts/server.sh"    6 minutes ago   Up Less than a second   0.0.0.0:3000->3000/tcp, :::3000->3000/tcp   ieat
18b170d24502   postgres:alpine   "docker-entrypoint.s…"   6 minutes ago   Up 1 second             0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   ieat-db
96c4ee691347   redis:alpine      "docker-entrypoint.s…"   6 minutes ago   Up 1 second             0.0.0.0:6379->6379/tcp, :::6379->6379/tcp   redis
fersoft@DESKTOP-9C6VMVN:~/ieat$
```

### Subir um docker-composer
```
fersoft@DESKTOP-9C6VMVN:~/ieat$ sudo docker-compose up
```

