This page serves to explain each step on how to start interacting with server


1) Make a `POST /gatekeeper/v1/oauth2/token` with this body:
```js
{
  "client_id": "5a02944ad05605078a17da82",
  "client_secret": "eqb16wYXmahv85m5NIPXeiJZDdXZscwlGGABPcBNO7a1mZj0rg_ZB9a_SM705Wcv5OMZVe7B1qO05i8SSjnfWMOAPkfI9n4gKCFeD8GHqu7Vacyhqr6O6bLB5hRXIec0wkpTYDZMSyZh6MbgZn_xhRHTEtIyhyZbNCXUNmWakEI",
	"grant_type":"client_credentials"
}
```
2) You will get a response like this back
```js
{
    "token_type": "Bearer",
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzY29wZSI6WyIqIl0sImlhdCI6MTUxMDQ1MTM5NCwiaXNzIjoid2FsZG8iLCJqdGkiOiI1YTA3YThjMmJmZjE3NDI1NzU1Y2ZlYmMifQ._mPSbLSLEgSqtvEvEMz4R6gGZRt6T7QxJ1l9632tqQA"
}
```
3) Make any further requests to `/v1/*` with this header:
`Authorization: Bearer <token>`
4) ???
5) Profit