Used to get a resource from the FIM Service using its object ID or an anchor attribute/value pair
## Request

| Method | URL |
| --- | --- |
| GET | /v2/resources/{id} |
| GET | /v2/resources/{id}?includePermissionHints={includePermissionHints} |
| GET | /v2/resources/{id}?locale={locale} |
| GET | /v2/resources/{id}?locale={locale}&includePermissionHints={includePermissionHints} |
| GET | /v2/resources/{objectType}/{anchorAttributeName}/{anchorAttributeValue} |
| GET | /v2/resources/{objectType}/{anchorAttributeName}/{anchorAttributeValue}?locale={locale} |

#### URL Parameters

| Parameter name | Description |
| --- | --- |
| {id} | The object ID of the resource |
| {locale} | Specifies the language code of the culture to localize the representation of the resource in. This requires the appropriate language packs to be installed on the FIM/MIM Service. e.g en-US, de-de, ja-jp, es-es, it-it. |
| {objectType} | The type of object to query |
| {anchorAttributeName} | The name of the attribute that can be used to find this resource by its unique anchor value |
| {anchorAttributeValue} | The value of the anchor attribute that uniquely identifies this resource |
| {includePermissionHints} | A Boolean value indicating if permission hints should be returned with the resource |
#### Request Body
This request type does not require a request body
## Response
#### Response Codes
See the topic on [[error handling]] for the response codes that this API call can return.
#### Response Body
This method will return a JSON-formatted response containing the attributes and value pairs of this resource. 
## Examples
### Get a resource by its ID
#### Request
```
GET /v2/resources/f03f50c0-f40a-4370-8531-e5d025d22cb2/
```
#### Response
```
HTTP/1.1 200 OK
```
```javascript
{
    "ObjectType": "Person",
    "ObjectID": "64f62191-b255-443b-bbe4-491a66300725",
    "ObjectSID": "AQUAAAAAAAUVAAAAFYLkaG78nJrWb05iFacCAA==",
    "CreatedTime": "2015-06-02T09:13:57.037",
    "Creator": "fb89aefa-5ea1-47f1-8890-abe7797d6497",
    "DomainConfiguration": "1aff46f4-5511-452d-bcbd-7f7b34b0fe14",
    "Manager": "64f62191-b255-443b-bbe4-491a66300725",
    "AccountName": "testuser",
    "AccountDisabled": true,
    "UnixUid": 554422,
    "DisplayName": "Test User",
    "Domain": "FIM-DEV1",
    "Email": "test.user@lithnet.local",
    "FirstName": "Test",
    "JobTitle": "Test User",
    "LastName": "User",
    "MVObjectID": "{7612EEDA-551E-E511-8CDB-005056B50BB9}",
    "jobTitles": [
        "Test1",
        "Test2"
    ],
}
```
### Get the localized representation of a resource
#### Request
```
GET /v2/resources/50193587-8093-4e93-9162-dcdc11a80641/?locale=it-IT
```
#### Response
```
HTTP/1.1 200 OK
```
```javascript
{
	"ObjectType": "ObjectTypeDescription",
	"ObjectID": "50193587-8093-4e93-9162-dcdc11a80641",
	"CreatedTime": "2015-05-26T19:22:43.483",
	"Description": "Definizione dichiarativa di un flusso di lavoro disponibile per l'esecuzione durante l'elaborazione delle richieste.",
	"DisplayName": "Definizione flusso di lavoro",
	"Name": "WorkflowDefinition",
	"UsageKeyword": "Microsoft.ResourceManagement.WebServices"
}
```
### Get a resource as well as the permission hints for each attribute
#### Request
```
GET /v2/resources/50193587-8093-4e93-9162-dcdc11a80641/?includePermissionHints=true
```
#### Response
```
HTTP/1.1 200 OK
```
```javascript
{
	"ObjectType": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "Person"
	},
	"ObjectID": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "7fb2b853-24f0-4498-9534-4e10589723c4"
	},
	"ObjectSID": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "AQUAAAAAAAUVABBAFYLkaG79nJrWb08iLRwCBA=="
	},
	"CreatedTime": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "2015-05-26T19:22:43.483"
	},
	"Creator": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "7fb2b853-24f0-4498-9534-4e10589723c4"
	},
	"DomainConfiguration": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "1aff46f4-5511-452d-bcbd-7f7b34b0fe14"
	},
	"AccountName": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "idm-us-fim-admin"
	},
	"DisplayName": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "idm-us-fim-admin"
	},
	"Domain": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "FIM-DEV1"
	},
	"MailNickname": {
		"PermissionHint": ["Add", "Create", "Modify", "Read", "Remove"],
		"Values": "idm-us-fim-admin"
	}
}
```