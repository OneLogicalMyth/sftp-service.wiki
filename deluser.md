# Example Command
```
curl -X POST -H 'Content-Type: application/json' -d '{"token":"some-random-token-string","username":"newuser"}' http://api-service.local/deluser
```
# Example Response
```
{
  "pfsense_result_code": 200,
  "remove_user_exit_code": 0
}
```
# Exit Code Info
The `pfsense_result_code` param will be the HTTP response code from pfsense so you can identify any issues with removal of the IPs and the `remove_user_exit_code` should always be 0 for success.