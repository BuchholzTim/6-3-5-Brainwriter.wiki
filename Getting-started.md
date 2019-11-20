## Installation steps
- Install [Node (10.x.x)](https://nodejs.org/en/) & Npm (6.x.x) (see [Tutorial](https://www.guru99.com/download-install-node-js.html))
- Install [Postgres](https://www.postgresql.org/download/)
- Execute `npm install` at `../Programming/Frontend` and `../Programming/Backend` to install all `node_modules` from the `package.json`
- Make a copy of `../Programming/Frontend/.env.bkup` and rename it to `.env` and set all parameters
- Make a copy of `../Programming/Backend/.env.bkup` and rename it to `.env` and set all parameters
- Create the Database in Postgres with the [CREATE DATABASE SCRIPT](https://github.com/Lilinsane/Frameworkbasierte-UI-Dev/wiki/Getting-started#create-database-script)

- Execute `npm start` in `../Programming/Frontend` and `../Programming/Backend` to execute the corresponding script in the `package.json`
- If the last step doesn't work install `nodemon` manually via `npm install -g nodemon`.
This however is not advised, as it installs `nodemon` globally for `node`. Theoretically `npm start` should execute just fine, as nodemon is listed as `devDependency`.

### Frontend
`npm install grommet grommet-icons styled-components --save`

## Ressources
### Database Entity-Relationship Diagram
The [Entity-Relationship Diagram](https://dbdiagram.io/d/5dbf2d7aedf08a25543d7468) for our Database was created on [dbdiagram.io](dbdiagram.io).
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