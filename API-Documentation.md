
***

## [Campsites] API  
The [campsites] API allows a logged in user to receive/update [campsite] data
* A logged in user can view all [campsites]. 
 * `GET /api/[spots]`
* A logged in user can view [campsites] based on search criteria 
 * `GET /api/[spots]/search`
* Users who also host [campsites] (and are logged in) should be able to post a new [campsite] available for stay.
 * `GET 


***
## [Bookings] API
* A logged in user should have access to all bookings 
 * `GET /api/users/:id/bookings`
* A logged in user should be able to create a booking 
 * `POST /api/users/:id/bookings`
* A logged in user should be able to 

