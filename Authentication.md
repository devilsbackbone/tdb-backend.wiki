Authentication with the API is done the following way:

1. Do a HTTP request, here represented with a CURL, to your preferred instance of the API, replace username and password with appropriate values.

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
  "username": "USERNAME",
  "password": "PASSWORD"
}' 'http://localhost:8080/auth'
```

2. You will receive a JWT token as text if successful, otherwise a JSON stating why you failed. If you need to see what your JWT token consists of, you can "decrypt" it at [https://jwt.io/](https://jwt.io/)

A typical token looks like this decrypted:

```
{
  "id": 1,
  "user_name": "admin",
  "user_role": [
    "admin",
    "user:1"
  ],
  "user_hash": "...",
  "exp": 1585060122,
  "nbf": 1582468112,
  "iat": 1582468122
}
```

3. Add the encrypted JWT token to your "Authorization" header, for example:

```
curl -X GET --header 'Accept: application/json' --header 'Authorization: INSERT_TOKEN_HERE' 'http://localhost:8080/v1/users'

```

4. If you try to access something you don't have access to, the error message will tell you so. If your token has ran out, you will have to reauthenticate - and the error message will tell you. Otherwise you will get the data you requested or action you asked it to do.