Totorial is taken from https://www.callicoder.com/spring-boot-jpa-hibernate-postgresql-restful-crud-api-example/

- Project starts like this:
    - [Project Setup](#projectSetup)
    - [configureApplicationProperties](#configureApplicationProperties)
    - [createRole](#createRole)
    - [createDatabase](#createDatabase)

# Steps to install postgres in local.
1. brew install postgresql@9.6
All available version can be see using command "brew search postgres"

2. Add ":/usr/local/Cellar/postgresql@9.6/9.6.6/bin" to .bash_profile
a. cd
b. vi .bash_profile
c. Put ":/usr/local/Cellar/postgresql@9.6/9.6.6/bin" and save.

2. Start postgres
pg_ctl -D /usr/local/var/postgresql@9.6 start

3. Check if postgres is running
"ps -ef | grep postgres"

4. Create USER, DATABASE, SCHEMA in postgress and GRANT SCHEMA using following queries:
```
CREATE USER root WITH
  LOGIN
  SUPERUSER
  INHERIT
  CREATEDB
  CREATEROLE
  NOREPLICATION;
```

```
CREATE DATABASE r4e_conquer
    WITH 
    OWNER = root
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;

CREATE SCHEMA r4e_schema
    AUTHORIZATION root;
```

```
GRANT ALL ON SCHEMA r4e_schema TO root;
```

5. Put "127.0.0.127 postgres" at "/etc/hosts"

```sudo vim /etc/hosts```

# Login to conquer(MERU - use you own)
a. psql r4e_conquer

b. set search_path='r4e_schema';

c. select * from node;

<a name="projectSetup">

# Project setup
1. Go to http://start.spring.io
1. Group: com.example
1. Artifact: postgres-demo
1. Generate Project
1. Unzip project
1. Clean the project using ```./gradlew cleanEclipse eclipse```

<a name="configureApplicationProperties">

**Configure application.properties**
```
## Spring DATASOURCE (DataSourceAutoConfiguration & DataSourceProperties)
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres_demo
spring.datasource.username= dilipyadav
spring.datasource.password=

# The SQL dialect makes Hibernate generate better SQL for the chosen database
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.PostgreSQLDialect

# Hibernate ddl auto (create, create-drop, validate, update)
spring.jpa.hibernate.ddl-auto = update
```

<a name="createRole">

**Create role 'dilipyadav'** 
1. ```postgres psql```
1. ```postgres=# CREATE ROLE dilipyadav WITH LOGIN SUPERUSER CREATEDB INHERIT CREATEROLE NOREPLICATION;```
Reference:- http://www.postgresqltutorial.com/postgresql-roles/

<a name="createDatabase">

**Create Database "postgres_demo"**
1. ```postgres=# CREATE DATABASE postgres_demo WITH OWNER = dilipyadav TABLESPACE = pg_default CONNECTION LIMIT = -1;```
Reference: http://www.postgresqltutorial.com/postgresql-create-database/