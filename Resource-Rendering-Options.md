The v2 API provides several different options for controlling how resources are represented via the API. These optional parameters can be used in conjunction with the following API calls
* [[Create a resource (v2)]]
* [[Get a resource (v2)]]
* [[Search for resources (v2)]]

## Requests
Augment the existing request and parameters with the additional parameters required

| Method | URL |
| --- | --- |
| GET | /v2/resources/{id}/?{valueFormat}&{includeNullAttributes}&{resourceFormat}&{arrayHandling} |
| GET | /v2/resources/?filter={filter}?{valueFormat}&{includeNullAttributes}&{resourceFormat}&{arrayHandling} |
| GET | /v2/resources/?objectType={objectType}&attributes={attributes}&{valueFormat}&{includeNullAttributes}&{resourceFormat}&{arrayHandling} |

#### URL Parameters

| Parameter name | Allowed Values | Description |
| --- | --- | --- |
| {valueFormat} | `default` `string` | Setting `valueFormat=string` will return all values as JSON strings. By default, numbers and Boolean values appear as their native JSON data types |
| {includeNullAttributes} | `true` `false` | Setting `includeNullAttributes=true` will return attributes that do not have a value. By default, attributes with null values are not returned in the response |
| {resourceFormat} | `default` `fixed` | Setting `resourceFormat=fixed` will present the resource in a format that is consumable without knowing the schema in advance. Rather than displaying attribute/value pairs, the resource is rendered as attribute objects, that have separate name and value properties.
| {arrayHandling} | `default` `all` | Setting `arrayHandling=all` forces all attribute values to be presented as arrays. By default, only attributes defined as multivalued in the FIM schema are presented as arrays.
