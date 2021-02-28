List of all stored tags.

## Request

Group    | Type   | Name          | Value            | Description
----     | ----   | ----          | -----            | -----------
URL      | GET    |               | /customers       | Base endpoint URL.
Header   | string | accept        | application/json | 
Header   | string | authorization | Bearer           | The authentication Json Web Token.
Query    | bool   | deleted       | true/false       | Default: false. If true, deleted resources will be included in the response.

### Example

```curl
curl --request GET \
  --url {base_url}/customers \
  --header 'accept: application/json' \
  --header 'authorization: Bearer {access_token}'
```

## Response

### 200 OK

The request was successful.

```json
{
  "data": [
    {
      "id": "integer",
      "name": "string",
      "created_at": "string<date-time>",
      "updated_at": "string<date-time>",
      "deleted_at": "null or string<date-time>"
    }
  ]
}
```

### 401 Unauthorized

The `authorization` header contains an invalid or expired JWT.