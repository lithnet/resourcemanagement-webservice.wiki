The API returns the following response codes. Note that IIS or the WCF stack may return codes in addition to those shown here

| Code | Description |
| --- | --- |
| 200 | The operation completed successfully |
| 202 | The operation completed, but is pending authorization |
| 400 | The request was malformed or incomplete |
| 403 | The user was not authorized to perform the operation |
| 404 | The specified resource could not be found |
| 500 | An internal error occurred |

The body of the request may return an ExceptionDetail object that contains details about the error that was encountered.
