Used to update a resource in the FIM Service using its object ID

## Request

| Method | URL |
| --- | --- |
| PUT | /v1/resources/{id} |

#### URL Parameters

| Parameter name | Description |
| --- | --- |
| {id} | The object ID of the resource to update |

#### Request Body
A JSON-formatted  list of attribute-value pairs to update
## Response
#### Response Codes
See the topic on [error handling] for the response codes that this API call can return.
#### Response Body
This method does not return a response body for a successful operation. See the topic on [error handling] for details on the response body returned for some exception types
## Examples
#### Request
```
UPDATE  /v1/resources/f03f50c0-f40a-4370-8531-e5d025d22cb2
```
```json
{
    "AccountName":"testuser9"
}
```
#### Response
```
HTTP/1.1 200 OK
```