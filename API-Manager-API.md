List all alerts for an API

`https://anypoint.mulesoft.com/apimanager/api/v1/organizations/{organizationId}/environments/{environmentId}/apis/{environmentApiId}/alerts`

`organizationId`
`environmentId`
`environmentApiId`

You can obtain all these IDs from the URL of the page that displays the API's alerts.

`https://anypoint.mulesoft.com/apimanager/atheedom/#/organizations/62ed43f4-6e0e-48ae-ac6c-8652108a3596/environments/f2ec10cc-7599-4de1-877d-32d08faa2be1/apis/15644183/alerts`

The Request

`GET https://anypoint.mulesoft.com/apimanager/api/v1/organizations/62ed43f4-6e0e-48ae-ac6c-8652108a3596/environments/f2ec10cc-7599-4de1-877d-32d08faa2be1/apis/15644183/alerts`
`HEADER: Authorization bearer xxxx-xxxx-xxxx-xxx-xxxxxxx`
`HEADER: X-ANYPNT-ORG-ID 62ed43f4-6e0e-48ae-ac6c-8652108a3596`

The Response:

`[`
    `{`
        `"apiAlertsVersion": "1.0.0",`
        `"api": {`
            `"id": 15644183,`
            `"name": "v1"`
        `},`
        `"condition": {`
            `"aggregate": "COUNT",`
            `"operator": "GREATER_THAN",`
            `"value": 1,`
            `"resourceType": "api"`
        `},`
        `"createdAt": 1553883986902,`
        `"enabled": true,`
        `"environmentId": "f2ec10cc-7599-4de1-877d-32d08faa2be1",`
        `"id": "9bf3a73f-8483-4f5e-ae1a-ed291ab2f0b8",`
        `"lastModified": 1553883986902,`
        `"name": "Alert1",`
        `"organizationId": "62ed43f4-6e0e-48ae-ac6c-8652108a3596",`
        `"period": {`
            `"repeat": 1,`
            `"duration": {`
                `"count": 1,`
                `"weight": "MINUTES"`
            `}`
        `},`
        `"policyId": 518445,`
        `"policyTemplate": {`
            `"id": "2",`
            `"name": "Rate limiting"`
        `},`
        `"recipients": [`
            `{`
                `"type": "user",`
                `"value": "28e8067b-6c65-4076-ab98-56b7c869154f",`
                `"lastName": "Theedom",`
                `"firstName": "Alex"`
            `}`
        `],`
        `"severity": "Info",`
        `"type": "api-policy-violation"`
    `}`
`]`