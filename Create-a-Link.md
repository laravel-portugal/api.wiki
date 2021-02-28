Store a new Link.

## Request

Group    | Type      | Name          | Value            | Description
----     | ----      | ----          | -----            | -----------
URL      | POST      |               | /links           | Base endpoint URL.
Header   | string    | accept        | application/json | Indicates the accepted response type.
Header   | string    | content-type  | application/json | Indicates the request content body type.
Header   | string    | authorization | Bearer: {token}  | Not required. The authenticated user token. If present, allows the system to verify submission policies and remove limitations.
Body     | uri       | link          |                  | Required. The link external URI where the information resides.
Body     | string    | title         |                  | Required. A title for the link resource.
Body     | string    | description   |                  | Required. A description for the link resource.
Body     | string    | author_name   |                  | Required. The submitter's name.
Body     | email     | author_email  |                  | Required. The submitter's email address.
Body     | binary    | cover_image   |                  | Required. A cover image for the link resource.
Body     | array[id] | tags          |                  | Required. An array of key/value pairs containing the `id` of tag resources to associate the link resource to.

### Example

```curl
curl --request POST \
  --url {base_url}/links \
  --header 'accept: application/json' \
  --header 'content-type: application/json' \
  --data '{
    "link": "string<hostname>",
    "title": "string",
    "description": "string",
    "author_name": "string",
    "author_email": "string<email>",
    "cover_image": "string<binary>",
    "tags": [
        [
            "id" => "int"
        ]
    ]
  }'
```

## Response

### 204 No Content

The request was successful.

### 401 Unauthorized

The request contains an invalid/expired/revoked authentication token.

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

### 429 Too Many Requests

When there are already five unapproved Link resources of a single author. Trusted User resources or User resources with `ADMIN` or `EDITOR` roles won't have any limit applied.