bifrost-payment

POST	/bifrost/payment/{scheme}

GET	/bifrost/payment/schemes

GET	/bifrost/payment/approvals/{partyId}

POST	/bifrost/payment/schemes/batch/{scheme}

GET	/bifrost/payment/status/{paymentId}

GET	/bifrost/payment/status/search/{paymentDescription}

3 valid profiles

java -jar -Dspring.profiles.active=local bifrost-payment-0.0.1-SNAPSHOT.jar java -jar -Dspring.profiles.active=sid bifrost-payment-0.0.1-SNAPSHOT.jar java -jar -Dspring.profiles.active=aws bifrost-payment-0.0.1-SNAPSHOT.jar

Topologies that need to be deployed