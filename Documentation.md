## Documentation

### Database

The Database is a Postgres-Database, whose structure can be explored here on [dbdocs](https://dbdocs.io/BuchholzTim/Brainwriter).

The [repository ](https://github.com/BuchholzTim/6-3-5-Brainwriter) contains a file named `brainwriter-database.dbml` in its root directory.  This file documents the structure of our database in the `Database Markup Language`. You can learn about it and its benefits [here](https://github.com/holistics/dbml/).

### Enviroment-Variables

#### Backend

```
#Database-Config
DB_HOST="localhost"
DB_NAME="brainwriter"
DB_USERNAME="brainwriter"
DB_PASSWORD="brainwriter"
DB_DIALECT="postgres"
DB_PORT="5432"

#Server
SERVER_PORT="3001"
CORS_ENABLE=true
CORS_USE_WHITELIST=false
CORS_WHITELIST=""
```

+ `DB_HOST`: Host of Database. Most likely `localhost`
+ `DB_NAME`: Name of your Database. If you use our Docker-Image, this will be `brainwriter`
+ `DB_USERNAME`, `DB_PASSWORD`: Username & Password of the Database
+ `DB_DIALECT`: Dialect of the Database. In our configuration this is `postgres`.
+ `DB_PORT`: Port the Database is running on. `5432` is the default postgres-port.



+ `SERVER_PORT`: Port the Backend-Server is running on.

+ `CORS_ENABLE`: If `true` [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) will be enabled.

+ `CORS_USE_WHITELIST`: Only used if `CORS_ENABLE` is `true`. If `true` a Whitelist will be used to let users connect.

+ `CORS_WHITELIST`: The Whitelist for the previous Option. 

  Multiple IPs will be separated by `|`, just like here:  `http://localhost|https://YOUR-SPECIAL-IP`

#### Frontend

```
REACT_APP_BACKEND_IP="http://localhost:"
REACT_APP_BACKEND_PORT="3001"
REACT_APP_PRODUCTION_BUILD=false
REACT_APP_SAFARI=false
```

+ `REACT_APP_BACKEND_IP`: IP of your Backend-Server
+ `REACT_APP_BACKEND_PORT`: Port of your Backend Server
+ `REACT_APP_PRODUCTION_BUILD`: 
  + If `true`: Redux-Dev Tools will be `disabled` and logging of some parameters in client console will be deactivated.
  + If `false`: Opposite of `true`. [Redux-Dev Tools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd) will be needed to access the Frontend.
+ `REACT_APP_SAFARI`: Enables Support for Remote-Redux-Devtools, as a Workaround, because Safari does not natively support the Redux-Dev-Extension.