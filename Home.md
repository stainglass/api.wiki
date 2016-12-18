


# Stainglass API

This is a list of services that makes it easy to different devices to get uniform services. The services will follow strict REST API standards.

Review Data Model to understand more on how the data is stored. Before adding any new API make sure you have addressed data model changes. It's important that services are consistent with API.

## Visitor Queue Entity

Visitor queue entity in the database stores list of documents that are created for each registered user as they use the kiosk. This entries to this entity is managed by different devices first being kiosk which adds new document. Secondly, service kiosk which removes the document once the visitor request is serviced.

To manage these functions there are three services -

1. Register a visitor 

Service URL /visitors

HTTP Method : Post
HTTP Respond : 200 OK


This services create a JSON object as stated in the data model section and submits to DB. Internally, the service connects to MongoDB or DynamoDB and stores the data.

2. De-Register a visitor

This service remove the identified document from the database.

Service URL /visitor/{id}

HTTP Method: DELETE
HTTP Response: 200 OK

This service connect to DB and removes the identified document from the collection.

3. Get all waiting visitors

This service will read the database and get all documents from the collection. The data will be sorted by time.

HTTP Method: GET
HTTP Response: 200 OK

## Software Stack

Rest based API is developed using Java Spring Boot framework and follows REST based protocol. Here are links to the documentation.

[RESTFul API](http://www.restapitutorial.com/lessons/httpmethods.html)

[Sprint Boot](https://projects.spring.io/spring-boot/)

[DynamoDB](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/AmazonDynamoDBClient.html)