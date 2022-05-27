
***

## Campsites API  
The [campsites] API allows a logged in user to receive/update campsite data
* A logged in user can view all campsites. 
 * `GET /api/spots`
* Users who also host campsites (and are logged in) should be able to host a new campsite to be available for stay.
 * `POST /api/spots`
* A user who owns a campsite can update or delete posts. 
 * `PUT /api/spots`
 * `DELETE /api/spots`
***
## Bookings API
* A logged in user should have access to all bookings 
 * `GET /api/bookings`
* A logged in user should be able to create a booking 
 * `POST /api/bookings`
 * `DELETE /api/bookings/:bookingId`
 *`PUT /api/bookings/:bookingId`


## Reviews API 
* A logged in user should be able to view all reviews for a spot. 
 * `GET /api/spots/:id/reviews` 
* A logged in user should be able to create a review on  spot 
 * `POST /api/spots/:id/reviews` 
