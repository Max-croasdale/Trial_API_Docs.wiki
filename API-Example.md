## bifrost-payment

POST	/bifrost/payment/{scheme}

GET	/bifrost/payment/schemes

GET	/bifrost/payment/approvals/{partyId}

POST	/bifrost/payment/schemes/batch/{scheme}

GET	/bifrost/payment/status/{paymentId}

GET	/bifrost/payment/status/search/{paymentDescription}

3 valid profiles

java -jar -Dspring.profiles.active=local bifrost-payment-0.0.1-SNAPSHOT.jar java -jar -Dspring.profiles.active=sid bifrost-payment-0.0.1-SNAPSHOT.jar java -jar -Dspring.profiles.active=aws bifrost-payment-0.0.1-SNAPSHOT.jar

Topologies that need to be deployed
|code|free|
|stealth|mode|

| Code | Name | Description |
| 200 | OK | Successful request |
| 204 | NO_CONTENT | Successful request but 0 results from topology |
| 403 | FORBIDDEN | Security failure |
| 404 | NOT_FOUND | Not found |
| 408 | REQUEST_TIMEOUT | Request failed due to no response from topology |
| 500 | INTERNAL_SERVER_ERROR | Other exceptions |
| 503 | SERVICE_UNAVAILABLE | API unavailable |> 1. 
***

***
