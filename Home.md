Welcome to the megha_api_documentation wiki!

Sample Idea on API Documentation:
### Introduction:
- > This API is used for bank functionalities.

### How to connect:
- > Base URL. URL: {{baseUrl}}/v1

### How to Authenticate:
- > Like from Token, OAUTH 

### Request and Response:
- > GET/POST/PUT/Delete and what we expect in response
-> For Get : 200 ok
  -> URL: {{baseUrl}}/v1/accounts
   ->Response:

{
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/accounts"
}
### Functionality:
     What we can do with stripe API
- you can check credit detail
- you can check bank details