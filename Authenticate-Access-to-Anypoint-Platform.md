**Step 1: Obtain OAuth 2.0 token**

POST anypoint.mulesoft.com/accounts/login
Content-Type: application/json
`{`
   `"username" : "joe",`
   `"password" : "password"`
`}`

Response:

`{`
    `"access_token": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx",`
    `"token_type": "bearer",`
    `"redirectUrl": "/home/"`
`}`

Reference: [Access Management API](https://anypoint.mulesoft.com/exchange/portals/anypoint-platform/f1e97bc6-315a-4490-82a7-23abe036327a.anypoint-platform/access-management-api/api/v1/pages/Authentication/)

