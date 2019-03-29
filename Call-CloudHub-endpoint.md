Step 1: Obtain OAuth 2.0 token

[Authenticate Access to Anypoint Platform](https://github.com/atheedom/CloudHub-Voice-Control/wiki/Authenticate-Access-to-Anypoint-Platform)

Step 2: Obtain the organization id

Log into Anypoint Platform. View information for the organization.

Step 3: Call the endpoint

`GET anypoint.mulesoft.com/cloudhub/api/v2/applications`
`HEADER Authorization:bearer ea27ee48-43d3-4d63-a71c-e7cf3c9ff167`
`X-ANYPNT-ORG-ID:f1f2a7eb-995f-456f-a295-62a9ec9285da`

Response:

List of all Mule Applications deployed to Cloud Hub.

