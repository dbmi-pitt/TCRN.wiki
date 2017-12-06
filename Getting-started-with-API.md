### API key
In order to use the TIES API, you will need to request an API key

### Signing API Requests

All API requests need to include an `Authorization` header that includes a `Bearer` signature that you create using the request parameters. If you are using the Java API client, the authorization header is automatically created and included in each request. For other languages you must construct the header using the following process.
