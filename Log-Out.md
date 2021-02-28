Revokes the authenticated user's bearer token.

## Request

Group    | Type      | Name          | Value            | Description
----     | ----      | ----          | -----            | -----------
URL      | POST      |               | /accounts/logout | Base endpoint URL.
Header   | string    | accept        | application/json | Indicates the accepted response type.
Header   | string    | authorization | Bearer: {token}  | Required. The authenticated user's JWT.

### Example

```curl
curl --request POST \
  --url {base_url}/accounts/logout \
  --header 'accept: application/json' \
  --header 'authorization: Bearer {token}'
```

## Response

### 200 OK

### 401 Unauthorized

The request contains an invalid/expired/revoked authentication token.

```json
{
  "errors": [
    {
      "input": "string",
    }
  ]
}
```