# The Anime-List API

The API has the capacity to get, create, edit and delete anime entries. 

***

## GET All Entries
To get all entries from the API. Send a GET request to the `/anime` endpoint.
Every entry has an _id attached to it. Which can be used to fetch a specific entry.

***

## GET One Entry
To get a specific entry from the API. Send a GET request to the `/anime` endpoint with the ID appended.

`/anime/5ee4e1d9ee34fe2da8218644`

***
## POST New User
To create, edit and delete entries you have to create a user account. Which upon login provides an authorization token.
To create a user account. Send a POST request to the /user/signup endpoint with the following JSON body:
```
{
    "email": "email_here",
    "password": "password_here"
}
```

***
## POST Login for new Token
To log into the account and get an authorization token. Send a POST request to the /user/login endpoint with the following JSON body:
```
{
    "email": "email_here",
    "password": "password_here"
}
```
The API will then send a response with a status message and an authorization token, which lasts for 1 hour.

***
## POST New Entry
To create an entry. Send a POST request to the `/anime` endpoint with the following data:
```
name
description
category
episode_count
animeImag
```
An Image can be uploaded and linked to an entry. Although it is not required.

***
## PATCH Entry
To edit a preexisting entry. Send a PATCH request to the `/anime` endpoint with the ID appended. Send the following JSON body:
```
[
    { "propName": "name", "value": "NEW_VALUE"},

    // Create multiple lines to change multiple fields.
    { "propName": "description", "value": "NEW_VALUE"},
]
```
If you want to replace one field then only one line is needed. If you want to replace multiple, then create multiple lines with different field names and values.

***
## DELETE Entry
To delete an entry. Send a DELETE request to the `/anime` endpoint with the ID appended. It will delete the entry.