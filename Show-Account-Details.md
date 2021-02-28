Shows details of the authenticated user.

## Request

Group    | Type   | Name          | Value            | Description
----     | ----   | ----          | -----            | -----------
URL      | GET    |               | /accounts/me     | Base endpoint URL.
Header   | string | accept        | application/json | Indicates the accepted response type.
Header   | string | authorization | Bearer: {token}  | Required. The authenticated user token.

### Example

```curl
curl --request GET \
  --url {base_url}/accounts/me \
  --header 'accept: application/json' \
  --header 'authorization: Bearer {token}'
```

## Response

### 200 OK

The request was successful.

```json
{
  "id": "integer",
  "name": "string",
  "email": "string<email>",
  "trusted": "bool",
  "created_at": "string<date-time>",
  "updated_at": "string<date-time>",
  "deleted_at": "null or string<date-time>"
}
```

### 401 Unauthorized

The request contains an invalid/expired/revoked authentication token.