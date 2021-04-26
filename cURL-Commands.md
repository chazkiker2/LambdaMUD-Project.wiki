# cURL Commands

## Table of Contents

- [cURL Commands](#curl-commands)
  - [Table of Contents](#table-of-contents)
  - [Collection](#collection)
  - [Registration](#registration)
  - [Login](#login)
  - [Initialize](#initialize)
  - [Move](#move)
  - [Say (NOT YET IMPLEMENTED)](#say-not-yet-implemented)

## Collection

- Register "/api/registration/"
- Login "/api/login"
- Initialize Player "/api/adv/init/"
- Move Player "/api/adv/move/"
- Say "/api/adv/say/"

## Registration

Request

```shell
curl -X POST -H "Content-Type: application/json" -d '{"username":"testuser", "password1":"testpassword", "password2":"testpassword"}' localhost:8000/api/registration/
```

Response

```json
{
  "key": "6b7b9d0f33bd76e75b0a52433f268d3037e42e66"
}
```

## Login

Request

```shell
curl -X POST -H "Content-Type: application/json" -d '{"username":"testuser", "password":"testpassword"}' localhost:8000/api/login/
```

Response

```json
{
  "key": "6b7b9d0f33bd76e75b0a52433f268d3037e42e66"
}
```

## Initialize

Request

Replace token string with logged-in user's auth token

```shell
curl -X GET -H 'Authorization: Token 6b7b9d0f33bd76e75b0a52433f268d3037e42e66' localhost:8000/api/adv/init/
```

Response

```json
{
  "uuid": "c3ee7f04-5137-427e-8591-7fcf0557dd7b", 
  "name": "testuser", 
  "title": "Outside Cave Entrance", 
  "description": "North of you, the cave mount beckons", 
  "players": []
}
```

## Move

Request: (Replace token string with logged-in user's auth token)

```shell
curl -X POST -H 'Authorization: Token 6b7b9d0f33bd76e75b0a52433f268d3037e42e66' -H "Content-Type: application/json" -d '{"direction":"n"}' localhost:8000/api/adv/move/
```

Response

```json
{
  "name": "testuser", 
  "title": "Foyer", 
  "description": "Dim light filters in from the south. Dusty\npassages run north and east.", 
  "players": [], 
  "error_msg": ""
}
```

Pusher Broadcast

- Players in previous room receive a message: `<name> has walked north.`
- Players in next room receive a message: `<name> has entered from the south.`

## Say (NOT YET IMPLEMENTED)

Request: (Replace token string with logged-in user's auth token)

```shell
curl -X POST -H 'Authorization: Token 6b7b9d0f33bd76e75b0a52433f268d3037e42e66' -H "Content-Type: application/json" -d '{"message":"Hello, world!"}' localhost:8000/api/adv/say/
```

Pusher Broadcast

- Players in current room receive a message: `<name> says "Hello, world!"`
