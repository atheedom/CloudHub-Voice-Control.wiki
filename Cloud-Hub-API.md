## Get the status of an API

GET https://anypoint.mulesoft.com/cloudhub/api/applications/**mobile-app-eapi**/status
**Not a secured endpoint**
**mobile-app-eapi** is the domain name of the API

## Stop or start an API
POST https://anypoint.mulesoft.com/cloudhub/api/applications/**mobile-app-eapi**/status
{
  "status": "stop" or "start"
}

## List runtime manager alerts

GET https://anypoint.mulesoft.com/cloudhub/api/v2/alerts

`{`
    `"data": [`
        `{`
            `"id": "2200b7e7-f8b7-41ca-a57e-01bcd80441d2",`
            `"name": "Memory",`
            `"severity": "INFO",`
            `"enabled": true,`
            `"organizationId": "62ed43f4-6e0e-48ae-ac6c-8652108a3596",`
            `"environmentId": "f2ec10cc-7599-4de1-877d-32d08faa2be1",`
            `"lastModified": 1552072175341,`
            `"createdAt": 1552072175341,`
            `"isSystem": false,`
            `"productName": "runtime-manager",`
            `"condition": {`
                `"value": 10,`
                `"operator": "GREATER_THAN",`
                `"resources": [`
                    `"*"`
                `],`
                `"periodMins": 1,`
                `"periodCount": 1,`
                `"type": "memory",`
                `"resourceType": "cloudhub-application"`
            `},`
            `"actions": [`
                `{`
                    `"subject": "${severity}: memory usage ${state}",`
                    `"userIds": [`
                        `"28e8067b-6c65-4076-ab98-56b7c869154f"`
                    `],`
                    `"type": "email",`
                    `"content": "Hello,\nYou are receiving this alert because:\nThe application ${resource} is now in an ${state} state, based on the condition 'memory ${operator} ${value}%'."`
                `}`
            `],`
            `"conditionType": "memory"`
        `}`
    `],`
    `"total": 1`
`}`

When the alarm was last triggered: https://anypoint.mulesoft.com/cloudhub/api/v2/alerts/2200b7e7-f8b7-41ca-a57e-01bcd80441d2/history


## Retrieve the vCore / worker usage

GET https://anypoint.mulesoft.com/cloudhub/api/organization/usage

Response
`{`
    `"standardConnectors": 0,`
    `"premiumConnectors": 0,`
    `"productionApplications": 0,`
    `"sandboxApplications": 11,`
    `"designApplications": 0,`
    `"productionWorkers": 0,`
    `"sandboxWorkers": 1.1,`
    `"designWorkers": 0,`
    `"staticIps": 0,`
    `"vpcs": 0,`
    `"vpns": 0,`
    `"loadbalancers": 0,`
    `"loadbalancerWorkers": 0,`
    `"deploymentGroups": 0`
`}`

## Ping

https://anypoint.mulesoft.com/cloudhub/api/ping

Response

`{`
    `"status": "OK"`
`}`

## List regions in use

https://anypoint.mulesoft.com/cloudhub/api/regions

`[`
    `{`
        `"id": "us-east-1",`
        `"name": "US East (N. Virginia)",`
        `"default": false`
    `},`
    `{`
        `"id": "us-east-2",`
        `"name": "US East (Ohio)",`
        `"default": true`
    `}`
`......`
`]`

Retrieve statistics for an application 

GET https://anypoint.mulesoft.com/cloudhub/api/v2/applications/mobile-app-eapi/dashboardStats

`{`
    `"events": {`
        `"1553801871000": 0,`
        `"1553802771000": 0`
    `},`
    `"workerStatistics": [`
        `{`
            `"id": "i-0ad0fad9d89be30b2",`
            `"statistics": {`
                `"diskReadBytes": {`
                    `"1553801820000": 0,`
                    `"1553802720000": 0`
                `},`
                `"networkIn": {`
                    `"1553801820000": 12893.2,`
                    `"1553802720000": 12397.6`
                `},`
                `"memoryTotalUsed": {`
                    `"1553801820000": 137166001.6,`
                    `"1553802720000": 141485597.33333334`
                `},`
                `"memoryPercentageUsed": {`
                    `"1553801820000": 27.98485205189113,`
                    `"1553802720000": 28.86614367015839`
                `},`
                `"cpu": {`
                    `"1553801820000": 1.2570652341700062,`
                    `"1553802720000": 1.2553703189157193`
                `},`
                `"memoryTotalMax": 490143744,`
                `"diskWriteBytes": {`
                    `"1553801820000": 0,`
                    `"1553802720000": 0`
                `},`
                `"networkOut": {`
                    `"1553801820000": 20292.533333333333,`
                    `"1553802720000": 20068.8`
                `}`
            `},`
            `"ipAddress": "18.222.39.223"`
        `}`
    `]`
`}`
