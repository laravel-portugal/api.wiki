List of a paginated set of stored links.

## Request

Group    | Type   | Name          | Value            | Description
----     | ----   | ----          | -----            | -----------
URL      | GET    |               | /links           | Base endpoint URL.
Header   | string | accept        | application/json | 
Query    | bool   | deleted       | true/false       | Default: false. If true, deleted resources will be included in the response.
Query    | int    | page          | 1                | Default: 1. Defined which page of resources to load. Each page is of 15 resources.
Query    | string | include       | tags             | Include detailed information of any Tag resource associated, under a `tags` key, in the response.

### Example

```curl
curl --request GET \
  --url {base_url}/links \
  --header 'accept: application/json'
```

## Response

### 200 OK

The request was successful.

```json
{
  "data": [
    {
      "id": "integer",
      "link": "string<hostname>",
      "title": "string",
      "description": "string",
      "author_name": "string",
      "author_email": "string<email>",
      "cover_image": "string<uri>",
      "created_at": "string<date-time>",
      "updated_at": "string<date-time>",
      "deleted_at": "null or string<date-time>"
    }
  ],
  "links": {
    "first": "string<uri>",
    "prev": "null or string<uri>",
    "next": "null or string<uri>"
  }
}
```

### 401 Unauthorized

The `authorization` header contains an invalid or expired JWT.