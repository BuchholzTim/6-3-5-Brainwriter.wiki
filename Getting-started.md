## Installation steps
- Node (10.x.x) & Npm (6.x.x) installieren
- Postgres installieren
- In ../Programming/Frontend & ../Programming/Frontend jeweils 'npm install' ausführen, um die spezifizierten node_modules aus der package.json zu installieren
- Kopie von ../Programming/Frontend/.env.bkup machen und in '.env' umbennen und die Parameter richtig setzen
- Kopie von ../Programming/Backend/.env.bkup machen und in '.env' umbennen und die Parameter richtig setzen
- In Postgres eine Datenbank anlegen, wie in ['CREATE DATABASE'](https://github.com/Lilinsane/Frameworkbasierte-UI-Dev/wiki/Getting-started#create-database) beschrieben

- In ../Programming/Frontend && ../Programming/Backend jeweils 'npm start' ausführen, um das korrespondierende Skript in der package.json zu starten
- Eventuell, sofern der letzte Schritt nicht funktioniert, noch 'nodemon' manuell über 'npm install -g nodemon' installieren

### Create Database
```postgresql
CREATE TABLE "Topics" (
  "id" SERIAL PRIMARY KEY,
  "moderatorID" int,
  "topic" varchar,
  "joinCode" varchar UNIQUE,
  "createdAt" timestamp NOT NULL DEFAULT (now()),
  "updatedAt" timestamp NOT NULL DEFAULT (now())
);

CREATE TABLE "Rooms" (
  "id" SERIAL PRIMARY KEY,
  "topicID" int,
  "createdAt" timestamp NOT NULL DEFAULT (now()),
  "updatedAt" timestamp NOT NULL DEFAULT (now())
);

CREATE TABLE "ChatMessages" (
  "id" SERIAL PRIMARY KEY,
  "authorID" int,
  "roomID" int,
  "content" varchar NOT NULL,
  "column" int NOT NULL,
  "row" int NOT NULL,
  "createdAt" timestamp NOT NULL DEFAULT (now()),
  "updatedAt" timestamp NOT NULL DEFAULT (now())
);

CREATE TABLE "Authors" (
  "id" SERIAL PRIMARY KEY,
  "name" varchar UNIQUE,
  "createdAt" timestamp NOT NULL DEFAULT (now()),
  "updatedAt" timestamp NOT NULL DEFAULT (now())
);

CREATE TABLE "Moderators" (
  "id" SERIAL PRIMARY KEY,
  "username" varchar UNIQUE,
  "pwHash" varchar,
  "createdAt" timestamp NOT NULL DEFAULT (now()),
  "updatedAt" timestamp NOT NULL DEFAULT (now())
);

ALTER TABLE "Topics" ADD FOREIGN KEY ("moderatorID") REFERENCES "Moderators" ("id");

ALTER TABLE "Rooms" ADD FOREIGN KEY ("topicID") REFERENCES "Topics" ("id");

ALTER TABLE "ChatMessages" ADD FOREIGN KEY ("authorID") REFERENCES "Authors" ("id");

ALTER TABLE "ChatMessages" ADD FOREIGN KEY ("roomID") REFERENCES "Rooms" ("id");
```