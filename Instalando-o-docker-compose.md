* criar o arquivo na raiz: docker-compose.yml
* colocar dentro do arquivo
```
version: "3.6"
services:
  ieat:
    image: dio_ieat
    build:
      context: .
    container_name: ieat
    hostname: ieat
    environment:
      - RAILS_ENV=development
      - DATABASE_HOST=postgres
      - DATABASE_USERNAME=postgres
      - DATABASE_PASSWORD=postgres
    volumes:
      - .:/eat:delegated
      - /ieat/node_modules
      - gems:/home/ieat:delegated
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
      - gems
    networks:
      - my_network

  gems:
    image: busybox:latest
    volumes:
    - /gems

  postgres:
    image: postgres:alpine
    container_name: ieat-db
    environment:
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_USER=postgress
    volumes:
      - pg-data:/var/lib/postgresql:delegated
    ports:
      - "5432:5432"

  redis:
    image: redis:alpine
    container_name: redis
    ports:
    - "6379:6379"

networks:
  my_network:
    driver: bridge
    name: eat

volumes:
  gems:
  pg-data:
  node_modules:

```

***
* rodar o comando: sudo docker-compose up
