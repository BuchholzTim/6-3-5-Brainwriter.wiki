## Installation steps
- Install Node (10.x.x) & Npm (6.x.x)
- Install Postgres
- Execute `npm install` at `../Programming/Frontend` and `../Programming/Frontend` to install all `node_modules` from the `package.json`
- Make a copy of `../Programming/Frontend/.env.bkup` and rename it to `.env` and set all parameters
- Make a copy of `../Programming/Backend/.env.bkup` and rename it to `.env` and set all parameters
- Create a Database in Postgres see [CREATE DATABASE](https://github.com/Lilinsane/Frameworkbasierte-UI-Dev/wiki/Getting-started#create-database) for a creating script

- In `../Programming/Frontend` and `../Programming/Backend` jeweils `npm start` ausführen, um das korrespondierende Skript in der `package.json` zu starten
- Eventuell, sofern der letzte Schritt nicht funktioniert, noch `nodemon` manuell über `npm install -g nodemon` installieren

## Ressources
### Create Database Script
```sql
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