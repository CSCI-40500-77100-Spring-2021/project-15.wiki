

## Design and Purpose:

This microservice was born from the part of our application that keeps track of Bicycle Kiosk locations around the city. This service
is a wrapper to a publicly accessible mySQL database, and is used to create/delete/update/manage all the locations that are used in our application. Eventually, this functionality will be expanded on to keep itself updated regularly with Kiosks that have been added or removed.

This Locations DB has the characteristics of a microservice because it is a compartmentalized part of our application. It handles a process that is considered a service on its own (i.e. database management of Bike Kiosk locations). It also (eventually) will keep that database actively updated with live changes to Kiosk layout. Because this is the sole location of this data, there is no need for data consistency.
This data is called from our application asynchronously.

[API Documentation]()
 