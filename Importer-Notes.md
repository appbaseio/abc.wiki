### Postgres

1. When using postgres as source, append `?sslmode=disable` to the uri to disable ssl otherwise you will have to put a certificate. 
2. When using `tail: true` with postgres, you might get the error `must be superuser or replication role to use replication slots`. You need a [REPLICATION role](https://www.postgresql.org/docs/9.1/static/sql-createrole.html) for this to work. (See [ALTER role](https://www.postgresql.org/docs/9.0/static/sql-alterrole.html))

