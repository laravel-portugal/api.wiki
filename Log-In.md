Authenticates a user account.

## Request

Group    | Type      | Name          | Value            | Description
----     | ----      | ----          | -----            | -----------
URL      | POST      |               | /accounts/login  | Base endpoint URL.
Header   | string    | accept        | application/json | Indicates the accepted response type.
Header   | string    | content-type  | application/json | Indicates the request content body type.
Body     | email     | username      |                  | Required. The account's username.
Body     | string    | password      |                  | Required. The account's password.

### Example

```curl
curl --request POST \
  --url {base_url}/accounts/login \
  --header 'accept: application/json' \
  --header 'content-type: application/json' \
  --data '{
    "username": "string<email>",
    "password": "string"
  }'
```

## Response

### 200 OK

```json
{
  "access_token": "string",
  "type": "string",
  "expired_in": "integer",
}
```

### 422 Unprocessable Entity

The request failed to pass validation.

```json
{
  "errors": [
    {
      "input": "string",
    }
  ]
}
```