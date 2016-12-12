


# Stainglass API

This is a list of services that makes it easy to different devices to get uniform services. The services will follow strict REST API standards.

Review Data Model to understand more on how the data is stored. Before adding any new API make sure you have addressed data model changes. It's important that services are consistent with API.

## Visitor Queue Entity

Visitor queue entity in the database stores list of documents that are created for each registered user as they use the kiosk. This entries to this entity is managed by different devices first being kiosk which adds new document. Secondly, service kiosk which removes the document once the visitor request is serviced.

To manage these functions there are three services -

1. 

