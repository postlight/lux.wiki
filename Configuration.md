### Database

Your database configuration is done in your `./config/database.json` file.

```
{
  "development": {
    "username": "root",
    "password": "root",
    "database": "app_name_dev",
    "host": "127.0.0.1",
    "dialect": "mysql",
    "logging": false
  },
  "test": {
    "username": "root",
    "password": "root",
    "database": "app_name_test",
    "host": "127.0.0.1",
    "dialect": "mysql",
    "logging": false
  },
  "production": {
    "username": "root",
    "password": "root",
    "database": "app_name_prod",
    "host": "127.0.0.1",
    "dialect": "mysql",
    "logging": false
  }
}
```