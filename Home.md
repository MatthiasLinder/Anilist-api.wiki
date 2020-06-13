# The Anime-List API

***

To create a user. Send a POST request to the [http://localhost:3000/user/signup](http://localhost:3000/user/signup) address with the following JSON body:

```
{
    `"email": "email_here",`
    `"password": "password_here"`
}
```

Afterwards you will receive a successful authentication message and a token string which can be used to pass several requests and in turn create, edit and delete data entries.

***
