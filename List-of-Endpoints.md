# List of endpoints

## /register

**Function:** registers an User into database. <br>
**Parameters:** _userName_, _password_ and _email_. <br>
**Type:** POST. <br><br>

Example:

> *curl --request POST localhost:8080/register -d "userName="Usuario1"&password="123456"&email="usuario1@squad1.com.br""*


## /register

**Function:** lists all Users from the database. <br>
**Parameters:** --- <br>
**Type:** GET. <br>

Example:

> *curl localhost:8080/register*

