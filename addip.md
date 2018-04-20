# Example Command
```
curl -X POST -H 'Content-Type: application/json' -d '{"token":"some-random-token-string","username":"newuser","extip":"2.2.2.2"}' http://api-service.local/addip
```
# Example Response
```
{
    "ip_added": "2.2.2.2"
    "username": "newuser"
}
```