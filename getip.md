# Example Command
```
curl -X POST -H 'Content-Type: application/json' -d '{"token":"some-random-token-string"}' http://api-service.local/getip
```
# Example Response
```
{
    "username": "newuser"
    "ip": "1.1.1.1"
    "status": "OK"
    "datetime": "2018-04-20T22:39:46.721168"
}
```
# Status responses

| Status           | Description                                                                                                          |
|------------------|----------------------------------------------------------------------------------------------------------------------|
| Ok               | The IP address obtained from pfsense has a valid SFTP account                                                        |
| Orphaned         | The IP address is still present on pfsense but the SFTP account has been deleted                                     |
| Manually Created | An IP address is present on pfsense that doesn't have valid description that can be parsed so assumed a manual entry |