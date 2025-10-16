FROM postgres:15.3-alpine
COPY ./init-database.sql /docker-entrypoint-initdb.d/
EXPOSE 5432
ENV POSTGRES_DB=nimc_db
ENV POSTGRES_USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_securepassword
