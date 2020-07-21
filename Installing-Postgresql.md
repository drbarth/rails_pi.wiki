Steps for installing Postgresql on a Pi.

* `sudo apt install postgresql postgresql-contrib`
* `sudo systemctl start postgresql`
* `sudo systemctl enable postgresql`
* `sudo su - postgres`
* `createuser --interactive`
  * `<user>`
  * `y`
* `createdb <database_name>`
* `psql`
  * `ALTER USER <user> WITH ENCRYPTED PASSWORD '<password>';`
  * `GRANT ALL PRIVILEGES ON DATABASE <database_name> TO <user>;`