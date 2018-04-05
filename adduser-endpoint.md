# Example Command
```
curl -X POST -H 'Content-Type: application/json' -d '{"token":"some-random-token-string","username":"newuser","extip":"1.1.1.1"}' http://api-service.local/adduser
```
# Example Response
```
{
    "username": "newuser"
    "password": "newpassword"
}
```